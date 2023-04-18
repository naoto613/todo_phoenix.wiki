undefined function rows/1 (expected Avalon.CsvImport.Attributes to define such a function or for it to be imported, but none are available)

以下のupdate_skusを実行した時にsub_append_tasksのapply(csv_rows)でargument errorが発生するんだけどどうしたらいい？

  def update_skus(target_item, path, user_id) do
    csv = File.stream!(path)

    Multi.new()
    |> sub_append_tasks(
      csv,
      &Attributes.sku_csv_update_list/1,
      &SKUContext.update_skus(&1, &2, user_id),
      target_item
    )
    |> Avalon.Repo.transaction()
    |> transaction_result(csv)
  rescue
    _ in RuntimeError ->
      {:error, :invalid}
  end

  def sub_append_tasks(multi, csv_rows, parser, task_func, target_item) do
    parser
    |> apply(csv_rows)
    |> Enum.reduce(multi, fn arg, m -> task_func.(m, arg) end)
  end

  def sku_csv_update_list(rows) do
    IO.inspect("rowsです")
    IO.inspect(rows)
    Enum.map(rows, fn line ->
      [ancestor_code, value] = String.trim_trailing(line) |> String.split(",")

      IO.inspect("ancestor_codeです")
      IO.inspect(ancestor_code)
      IO.inspect("valueです")
      IO.inspect(value)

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


