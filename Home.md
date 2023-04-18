cannot use ^ancestor_code outside of match clauses

def sku_csv_update_list(rows, target_item) do
    IO.inspect("rowsです")
    IO.inspect(rows)
    Enum.map(rows, fn line ->
      [ancestor_code, value] = String.trim_trailing(line) |> String.split(",")

      IO.inspect("ancestor_codeです")
      IO.inspect(ancestor_code)
      IO.inspect("valueです")
      IO.inspect(value)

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
      |> Enum.reject(&is_nil(elem(&1, 1)))
      |> Map.new()
    end)
  end