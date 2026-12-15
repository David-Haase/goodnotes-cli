# Find a Goodnotes regression test

From the repository root, append a selector below to `uv run --locked python -m pytest -q -rs`.
Run all affected rows. Read the assertions before reusing a result. A skipped case leaves its behavior unverified.
CI checks that pytest collects the selectors in the last column.

## Through the selected executable

These scenarios run in [generated acceptance](../docs/verification.md) against the checkout or the selected installation. Use the runner with `--cli` for claims about a particular installation. To audit command coverage, compare the keys of `commands` and `advanced_commands` from that executable's `schema` with the distinct commands in `journey_metrics.journeys[].requests[]`. Check the assertions too. A recorded call alone establishes no behavior.

| Behavior | Observable result | Pytest selector |
| --- | --- | --- |
| Schema, doctor, snapshot, watch and tree | The snapshot arguments match the command. Access checks and standalone capture leave no active cache. A bounded watch sees a later rename while the saved copy keeps the original name. | `tests/journeys/test_study_journeys.py::test_study_standalone_snapshot_and_watched_cache_are_independent` |
| Scan PDFs, attach a PDF and export | Without an index, a scan finds the matching page and flags incomplete coverage. The annotated export preserves the requested order, warns that ink is unverified and refuses overwrite. | `tests/journeys/test_study_journeys.py::test_study_pdf_fallback_and_registered_page_order` |
| Browse, resolve, read and search | The same snapshot serves the folder, document, page and handwriting hit. The excerpt keeps the match after Unicode expansion. | `tests/journeys/test_study_journeys.py::test_captured_cli_search_snippet_keeps_unicode_casefold_match_and_cache_readonly` |
| Export, edit, refresh and bundle | The saved PDF stays unchanged. New page evidence reflects the edit. | `tests/journeys/test_study_journeys.py::test_study_export_discuss_edit_refresh_selected_pages` |
| Page movement, deletion and expiry | A stale generation fails. Stable IDs follow moves and expired images can be regenerated. | `tests/journeys/test_study_journeys.py::test_study_stable_identity_stale_snapshot_deleted_page_and_expired_artifact` |
| Cropped and rotated pages | Ink and the background marker land on independent coordinates. The exported PDF keeps its boxes and matches the bundle pixels. | `tests/journeys/test_study_journeys.py::test_native_bundle_and_export_align_ink_with_crop_and_rotation` |
| Native shapes and images | Compare actual marks against independently drawn references, including small details. | `tests/journeys/test_study_journeys.py::test_study_supported_native_schema_matrix_matches_independent_references` |
| Mixed native support | Preserve the supported marks and report partial coverage. | `tests/journeys/test_study_journeys.py::test_study_unsupported_native_variants_keep_partial_mixed_page_output` |
| Partial bundle and failed publication | A failed image retains text and page context. A request with no usable images leaves no output. | `tests/journeys/test_study_journeys.py::test_study_unsupported_only_native_variants_fail_with_page_context_and_cleanup` |
| Native image metadata | Render, export and cached bundle preserve the missing-field warning. | `tests/journeys/test_study_journeys.py::test_study_omitted_image_field_6_metadata_survives_render_export_and_cached_bundle` |
| Ellipse | The expected region contains ink. The bundle reports a rendered path and retains partial coverage. | `tests/journeys/test_study_journeys.py::test_study_supported_ellipse_control_renders_through_installed_cli` |
| Unavailable visual evidence | A native request cannot silently succeed with only a background. | `tests/journeys/test_study_journeys.py::test_study_visual_evidence_never_silently_falls_back` |

## Additional checks

These target the checkout or the verification harness. A passing installed receipt alone cannot establish these outcomes.

| Behavior | Observable result | Pytest selector |
| --- | --- | --- |
| Help and schema | The primary command index agrees across entry points. | `tests/interface/test_interface_workflow.py::test_primary_help_and_schema_share_a_small_command_index` |
| Doctor and access | An access check leaves an uninitialized cache absent. | `tests/interface/test_cli.py::test_doctor_access_only_reports_uninitialized_cache_without_creating_it` |
| Tree, listing and search scope | A selected root excludes foreign documents and page metadata. | `tests/reader/test_library_roots.py::test_selected_root_excludes_foreign_catalog_search_and_page_metadata` |
| Pagination and projection | Selected fields retain the next offset and snapshot. | `tests/interface/test_output.py::test_row_projection_retains_sibling_pagination_and_snapshot` |
| Read budgets | Handwriting text respects the character budget and reports truncation. | `tests/interface/test_cli.py::test_read_reports_budget_and_preserves_handwriting` |
| Index unavailable | Preserve the search scope and suggest a PDF scan. | `tests/interface/test_cli.py::test_unavailable_search_index_returns_scoped_coverage_and_pdf_fallback` |
| Scan and render | A missing attachment stays visible in diagnostics and produces no output file. | `tests/journeys/test_audit_workflow.py::test_captured_missing_relative_pdf_keeps_diagnostic_through_scan_and_render` |
| PDF registration and export | Use the annotated attachment and refuse overwrite. | `tests/interface/test_cli.py::test_attach_export_annotated_and_no_overwrite` |
| Partial bundle | Failed pages preserve their error and unknown image metadata. | `tests/interface/test_agent_output.py::test_brief_partial_bundle_preserves_page_error_and_unknown_image_metadata` |
| Snapshot capture | The read-only copy and marker agree on the projection hash. Source bytes stay intact. | `tests/storage/test_snapshot.py::test_snapshot_copies_core_files_and_writes_marker_last` |
| Interrupted sync | Clean up owned staging and retain the prior active pointer. | `tests/storage/test_cache.py::test_interrupted_capture_cleans_partial_staging_and_preserves_pointer` |
| Concurrent readers | The old view survives while capture proceeds and publication waits. | `tests/storage/test_cache.py::test_old_reader_holds_snapshot_while_capture_progresses_and_publication_waits` |
| Watch | Native WAL edits, movement and erasure reach new renders without manual sync. | `tests/journeys/test_native_workflow.py::test_watch_refreshes_native_wal_edits_moves_and_erasure_without_manual_sync` |
| Explicit outputs | Reject writes into the source before mutation. | `tests/interface/test_source_output.py::test_synced_custom_source_rejects_explicit_visual_output_before_mutation` |
| Managed outputs | Expiry leaves explicitly saved files intact. | `tests/journeys/test_storage_workflow.py::test_managed_expiry_preserves_explicitly_saved_outputs` |
| Visual comparison controls | The same rule rejects missing or shifted ink, wrong pages and blank images. | `tests/verification/test_verification_reference.py::test_same_rule_rejects_missing_shifted_wrong_page_and_blank` |
| Installation identity | A stale package with the same version cannot qualify. | `tests/verification/test_verification_targets.py::test_real_installed_package_with_same_version_but_stale_source_blocks` |
| Receipt integrity | A change during verification invalidates the run. | `tests/verification/test_verification_runner.py::test_tree_change_during_acceptance_invalidates_receipt` |

For an uncovered behavior, start from the nearest fixture and add the smallest failing case. Keep one selector per row and update the row when moving a test.
