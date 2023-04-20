def update_skus(multi, attrs, user_id) do
    ancestor_code = attrs["ancestor_code"]
    find_task = {:find_sku, ancestor_code}

    # 通しコードをもとにSKUのIDを取得
    query =
      from(s in SKU,
        where: s.ancestor_code == ^ancestor_code,
        select: s.id
      )

    id = Repo.one(query)

    multi
    |> Multi.run(find_task, fn _, _ ->
      id
      |> get_sku_for_update()
      |> then(fn
        %{} = sku -> {:ok, sku}
        nil -> {:error, :not_exists}
      end)
    end)
    |> Multi.update({:update_sku_tbi, ancestor_code}, fn %{^find_task => sku} ->
      update_changeset(sku, attrs, user_id)
    end)
    |> Multi.merge(fn %{^find_task => sku} ->
      sku.goods_units
      |> Enum.map(fn goods_unit ->
        changeset = GoodsUnitContext.unsafe_put_default_delivery_service(goods_unit)

        Multi.update(
          Multi.new(),
          {:update_good_unit_delivery_service, goods_unit.id},
          changeset
        )
      end)
      |> Enum.reduce(Multi.new(), &Multi.append(&2, &1))
    end)
    |> add_cooperation_event(%EventConfig{
      destination: :ISEULT,
      schema: "product_versions",
      task_name: {:update_sku_tbi, ancestor_code},
      gen_args_function: &%{"id" => &1.product_version_id}
    })
  rescue
    _ in RuntimeError ->
      {:error, :invalid}
  end

上記処理について、以下のようなテストを書いているんだが何も値が取れなくてテストができない。どうしたらいい？

describe "update_skus/3" do
    test "gen task" do
      user = insert(:user)
      sku = insert(:overseas_sku)
      IO.inspect("テｓｔです")
      attrs = %{ancestor_code: sku.ancestor_code, vendor_product_color: "テストカラー"}
      IO.inspect(SKUContext.update_skus(
        Multi.new(),
        attrs,
        user.id
      ))

      assert %{
               operations: [
                 {{:update_sku_tbi, "foo"}, {:run, _}},
                 {{:find_sku, "foo"}, {:run, _}}
               ]
             } =
               SKUContext.update_skus(
                 Multi.new(),
                 attrs,
                 user.id
               )
    end

    test "成功" do
      user = insert(:user)
      sku = insert(:overseas_sku, vendor_product_color: "修正前カラー")

      attrs = %{ancestor_code: sku.ancestor_code, vendor_product_color: "テストカラー"}

      assert {:ok, res} =
               SKUContext.update_skus(Multi.new(), attrs, user.id)
               |> Avalon.Repo.transaction()

      updated_sku = Map.get(res, {:update_sku_tbi, sku.ancestor_code})
      assert updated_sku.vendor_product_color == "テストカラー"
    end

    test "失敗" do
      user = insert(:user)
      sku = insert(:overseas_sku)

      attrs = %{ancestor_code: sku.ancestor_code, test: "テスト"}

      {:error, %Ecto.Changeset{}} = SKUContext.update_skus(Multi.new(), attrs, user.id)
    end
  end