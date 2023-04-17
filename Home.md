cannot invoke remote function String.Chars.to_string/1 inside a match

def update_skus(target_item, path, user_id) do
    path
    |> File.stream!()
    |> Enum.reduce(Multi.new(), fn line, multi ->
      [ancestor_code, value] = String.trim_trailing(line) |> String.split(",")

      # 通しコードをもとにSKUのIDを取得
      query =
        from(s in SKU,
          where: s.ancestor_code == ^ancestor_code,
          select: s.id)
      id = Repo.one(query)

      attrs = case Enum.find([SKU, TradeBaseInformation, OrderingBaseInformation], fn x -> target_item in Enum.map(x.__schema__(:fields), &to_string/1) end) do
        SKU ->
          %{target_item => value}
        TradeBaseInformation ->
          %{"trade_base_information" => %{
              target_item => value
            }
          }
        OrderingBaseInformation ->
          %{"ordering_base_information" => %{
            target_item => value
          }
        }
        nil ->
          {:error, "Invalid target item"}
      end

      multi
      |> Multi.run("get_sku_#{id}", fn _, _ ->
        id
        |> get_sku_for_update()
        |> then(fn
          %{} = sku -> {:ok, sku}
          nil -> {:error, :not_exists}
        end)
      end)
      |> Multi.update("update_sku_#{id}", fn %{"get_sku_#{id}" => sku} ->
        update_changeset(sku, attrs, user_id)
      end)
      |> Multi.merge(fn %{"get_sku_#{id}" => sku} ->
        sku.goods_units
        |> Enum.map(fn goods_unit ->
          changeset = GoodsUnitContext.unsafe_put_default_delivery_service(goods_unit)

          Multi.update(
            multi,
            {"update_good_unit_delivery_service_#{goods_unit.id}", goods_unit.id},
            changeset
          )
        end)
        |> Enum.reduce(multi, &Multi.append(&2, &1))
      end)
    end)
    |> Avalon.Repo.transaction()
  rescue
    _ in RuntimeError ->
      {:error, :invalid}
  end