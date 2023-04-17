def update_skus(target_item, path, user_id) do
    path
    |> File.stream!()
    |> Enum.reduce(Ecto.Multi.new(), fn line, multi ->
      [ancestor_code, value] = String.trim_trailing(line) |> String.split(",")

      # 通しコードをもとにSKUのIDを取得
      query =
        from(s in SKU,
          where: s.ancestor_code == ^ancestor_code,
          select: s.id)
      sku_id = Repo.one(query)

      case Enum.find([SKU, TradeBaseInformation, OrderingBaseInformation], fn x -> target in Enum.map(x.__schema__(:fields), &to_string/1) end) do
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
    end)
    # |> Avalon.Repo.transaction()
    # |> transaction_result(csv)
  rescue
    _ in RuntimeError ->
      {:error, :invalid}
  end