以下のupdate_skusを実行した時にsku_update_append_tasksのapply(csv_rows, target_item)で「(ArgumentError) errors were found at the given arguments:
avalon-app-1  | 
avalon-app-1  |   * 1st argument: not an atom
avalon-app-1  |   * 2nd argument: not an atom
avalon-app-1  |   * 3rd argument: not a list
avalon-app-1  | 
avalon-app-1  |         :erlang.apply(&Avalon.MDSE.CsvRegister.Attributes.sku_csv_update_list/2, [%{ancestor_code: "MRZPS-8VCJR-SKNFN", target_value: "9000"}, %{ancestor_code: "MRZPS-8VCJR-48R47", target_value: "2350"}, %{ancestor_code: "FPYNC-RR4B6-PTWNW", target_value: "1122"}], "container_loading_cbm")」というエラーが発生するんだけどどうしたらいい？

  def update_skus(target_item, path, user_id) do
    csv = read_sku_update_csv(path)

    Multi.new()
    |> sku_update_append_tasks(
      csv,
      &Attributes.sku_csv_update_list/2,
      &SKUContext.update_skus(&1, &2, user_id),
      target_item
    )
    |> Avalon.Repo.transaction()
    |> transaction_result(csv)
  rescue
    _ in RuntimeError ->
      {:error, :invalid}
  end

  def read_sku_update_csv(path) do
    path
    |> File.stream!()
    |> CSV.decode!(headers: false)
    |> Enum.map(fn x -> sanitized_map(%{ancestor_code: Enum.at(x, 0), target_value: Enum.at(x, 1)}) end)
  end

  def sku_update_append_tasks(multi, csv_rows, parser, task_func, target_item) do
    parser
    |> apply(csv_rows, target_item)
    |> Enum.reduce(multi, fn arg, m -> task_func.(m, arg) end)
  end