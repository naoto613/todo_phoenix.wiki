def get_related_product_versions_ids_task(multi) do
    Multi.run(multi, :get_related_product_versions_ids, fn repo, tasks ->
      tasks
      |> Enum.map(fn
        {{:update_sku_tbi, _}, %MDSE.SKU{id: id}} -> id
        _ -> nil
      end)
      |> Enum.reject(&is_nil/1)
      |> Enum.uniq()
      |> then(&{:ok, &1})
    end)
  end