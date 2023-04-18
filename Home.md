def sku_csv_update_list(rows, target_item) do
    Enum.map(rows, fn r ->
      ancestor_code = r["ancestor_code"]
      value = r["target_value"]
      case Enum.find([SKU, TradeBaseInformation, OrderingBaseInformation], fn x -> target_item in Enum.map(x.__schema__(:fields), &to_string/1) end) do
        SKU ->
          %{
            "ancestor_code" => ancestor_code,
            target_item => value
          }
        TradeBaseInformation ->
          %{
            "ancestor_code" => ancestor_code,
            "trade_base_information" => %{
              target_item => value
            }
          }
        OrderingBaseInformation ->
          %{
            "ancestor_code" => ancestor_code,
            "ordering_base_information" => %{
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