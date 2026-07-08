# Graph Report - C:\Users\guohw\Desktop\py\graphify\graphify  (2026-07-08)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1825 nodes · 3748 edges · 87 communities (81 shown, 6 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 345 edges (avg confidence: 0.73)
- Token cost: 6,643 input · 5,767 output

## Community Hubs (Navigation)
- Language Extractors
- File Stem & Extraction
- Type Reference Collection
- Query Logging
- Symbol Resolution Augmentation
- API Server & Sanitization
- PR Impact Analysis
- Entity Deduplication
- Extraction & Disambiguation
- Export & Cypher
- JS Symbol Resolution
- Git Hooks Installation
- Platform Uninstallation
- Symbol Disambiguation
- Graph Analysis
- File Watching & Updates
- LLM Backend Calls
- Cache Management
- LLM Community Labeling
- Callflow HTML Generation
- Graph Building & Merging
- File Slicing
- Pascal & .NET Extraction
- Backend Extraction
- Security & IP Blocking
- SCIP Ingestion
- Mermaid Graph Generation
- File Detection & Classification
- Platform Installation
- Section & Community Labeling
- Extraction Diagnostics
- Webpage Ingestion
- Global Graph Management
- Flow Chain & Cards
- Blade/Elixir/Razor Extractors
- Section Card Generation
- Community Detection
- Cross-File Call Resolution
- CLI & Kilo Plugin
- Package Manifest Extraction
- File Ignoring & VCS
- Claude/Codebuddy Setup
- MCP Config Extraction
- Main CLI & Repo Cloning
- Affected Node Analysis
- Semantic Cleanup
- Google Workspace Export
- Vision Image Handling
- Audio Transcription
- Token Reduction Benchmark
- Wiki Generation
- Office File Conversion
- Agents & AMP Installation
- Graph Reconciliation
- C# Cross-File Resolution
- Metadata Sanitization
- Tree HTML Generation
- Node/Edge Normalization
- Cargo Workspace Introspection
- Incremental Detection
- Manifest Management
- ObjC/C++ Extractors
- JS/TS Import Analysis
- Gemini/Codex Hooks
- Output Path Configuration
- Section Normalization
- Label Humanization
- TS Decorator Analysis
- LLM Call Utilities
- Language Configuration
- PostgreSQL Introspection
- Extraction Validation
- Label Deduplication
- Environment Command Parsing
- Lua Import Resolution
- Batch Community Labeling
- Swift Pre-Scan
- Antigravity Installation
- Graphify Package Init
- Graph Path Validation
- Edge Deduplication
- Node Deduplication
- Graph Prefixing
- Extractors Package Init
- Resource Limits
- Python Type Ref Collection

## God Nodes (most connected - your core abstractions)
1. `main()` - 80 edges
2. `_read_text()` - 77 edges
3. `_make_id()` - 70 edges
4. `_file_stem()` - 44 edges
5. `_rebuild_code()` - 41 edges
6. `_extract_generic()` - 31 edges
7. `_collect_js_symbol_resolution_facts()` - 30 edges
8. `write_callflow_html()` - 29 edges
9. `extract()` - 27 edges
10. `extract_files_direct()` - 22 edges

## Surprising Connections (you probably didn't know these)
- `_enforce_graph_size_cap_or_exit()` --calls--> `check_graph_file_size_cap()`  [INFERRED]
  __main__.py → security.py
- `_run_hook_guard()` --calls--> `out_path()`  [INFERRED]
  __main__.py → paths.py
- `main()` --calls--> `format_affected()`  [INFERRED]
  __main__.py → affected.py
- `main()` --calls--> `god_nodes()`  [INFERRED]
  __main__.py → analyze.py
- `main()` --calls--> `suggest_questions()`  [INFERRED]
  __main__.py → analyze.py

## Import Cycles
- None detected.

## Communities (87 total, 6 thin omitted)

### Community 0 - "Language Extractors"
Cohesion: 0.04
Nodes (72): _contained_in_package(), extract_astro(), extract_c(), extract_cpp(), extract_csharp(), _extract_generic(), extract_groovy(), extract_java() (+64 more)

### Community 1 - "File Stem & Extraction"
Cohesion: 0.04
Nodes (68): _cpp_preprocess(), extract_apex(), extract_bash(), extract_dart(), extract_delphi_form(), extract_dm(), extract_dmf(), extract_dmi() (+60 more)

### Community 2 - "Type Reference Collection"
Cohesion: 0.03
Nodes (70): _c_collect_type_refs(), _cpp_collect_type_refs(), _csharp_attribute_names(), _csharp_collect_type_refs(), _csharp_member_type_table(), _csharp_pre_scan_interfaces(), _csharp_type_parameters_in_scope(), _get_c_func_name() (+62 more)

### Community 3 - "Query Logging"
Cohesion: 0.06
Nodes (65): datetime, _log_path(), log_query(), _log_responses(), nodes_from_result(), Any, Path, Query logging for graphify — append-only JSONL, fail-silent. (+57 more)

### Community 4 - "Symbol Resolution Augmentation"
Cohesion: 0.05
Nodes (61): _augment_systemverilog_semantics(), _collect_python_symbol_resolution_facts(), _csharp_classify_base(), _csharp_extra_walk(), _csharp_namespace_id(), _csharp_namespace_name(), _dmm_type_path(), extract_dmm() (+53 more)

### Community 5 - "API Server & Sanitization"
Cohesion: 0.06
Nodes (56): Strip control characters and cap length.      Safe for embedding in JSON data, sanitize_label(), _ApiKeyMiddleware, _bfs(), _build_http_app(), _build_server(), _communities_from_graph(), _community_header() (+48 more)

### Community 6 - "PR Impact Analysis"
Cohesion: 0.11
Nodes (44): attach_graph_impact(), bold(), build_community_labels(), _c(), _ci_icon(), _classify(), cmd_prs(), compute_pr_impact() (+36 more)

### Community 7 - "Entity Deduplication"
Cohesion: 0.08
Nodes (36): _crossfile_fileanchored_blocked(), deduplicate_entities(), _entropy(), _is_code(), _is_variant_pair(), _llm_tiebreak(), _make_minhash(), _norm() (+28 more)

### Community 8 - "Extraction & Disambiguation"
Cohesion: 0.05
Nodes (47): _canonicalize_csharp_namespace_nodes(), _check_tree_sitter_version(), _decldef_class_stem(), _disambiguate_colliding_node_ids(), extract(), _extract_parallel(), _extract_sequential(), _extract_single_file() (+39 more)

### Community 9 - "Export & Cypher"
Cohesion: 0.07
Nodes (44): attach_hyperedges(), backup_if_protected(), _cap_filename(), _cypher_escape(), _cypher_label(), _dedup_node_filenames(), _git_head(), _html_script() (+36 more)

### Community 10 - "JS Symbol Resolution"
Cohesion: 0.06
Nodes (44): _apply_symbol_resolution_facts(), _augment_js_reexport_edges(), _augment_symbol_resolution_edges(), _collect_js_symbol_resolution_facts(), _js_call_identifier(), _js_default_export_name(), _js_default_import_name(), _js_export_clause() (+36 more)

### Community 11 - "Git Hooks Installation"
Cohesion: 0.09
Nodes (37): _detached_launch(), _git_root(), _hooks_dir(), install(), _install_hook(), Path, Return a POSIX-sh line that runs ``rebuild_body`` as a detached background, Walk up to find .git directory. (+29 more)

### Community 12 - "Platform Uninstallation"
Cohesion: 0.10
Nodes (41): _agents_platform_uninstall(), _agents_uninstall(), _amp_uninstall(), _antigravity_uninstall(), claude_uninstall(), codebuddy_uninstall(), _cursor_uninstall(), _devin_rules_uninstall() (+33 more)

### Community 13 - "Symbol Disambiguation"
Cohesion: 0.09
Nodes (40): disambiguate_ambiguous_candidates(), _is_test_path(), _path_proximity_winner(), Resolve an ambiguous bare-name call to one candidate, or ``None``.      Shared, Classify a source path as a test path (case-insensitive, segment-aware)., Pick the candidate whose source file is closest to the call site.      ``candi, _bash_make_id(), build_label_index() (+32 more)

### Community 14 - "Graph Analysis"
Cohesion: 0.10
Nodes (37): _cross_community_surprises(), _cross_file_surprises(), _cross_language(), _file_category(), find_import_cycles(), god_nodes(), graph_diff(), _is_concept_node() (+29 more)

### Community 15 - "File Watching & Updates"
Cohesion: 0.10
Nodes (37): _canonical_graph_for_compare(), _canonical_topology_for_compare(), _changed_path_candidates(), _check_shrink(), check_update(), _drain_pending(), _git_head(), _has_non_code() (+29 more)

### Community 16 - "LLM Backend Calls"
Cohesion: 0.16
Nodes (20): _backend_pkg_hint(), _call_azure(), _call_bedrock(), _call_claude(), _call_claude_cli(), _call_openai_compat(), _extraction_system(), _parse_llm_json() (+12 more)

### Community 17 - "Cache Management"
Cohesion: 0.11
Nodes (34): _absolutize_source_files_in(), _body_content(), cache_dir(), cached_files(), cached_word_count(), check_semantic_cache(), _cleanup_stale_ast_entries(), clear_cache() (+26 more)

### Community 18 - "LLM Community Labeling"
Cohesion: 0.09
Nodes (26): BaseException, _community_label_lines(), _custom_providers_path(), estimate_cost(), generate_community_labels(), _get_tokenizer(), label_communities(), _load_custom_providers() (+18 more)

### Community 19 - "Callflow HTML Generation"
Cohesion: 0.09
Nodes (30): CallflowOptions, classify_edges(), first_list(), html_comment_text(), infer_project_name(), load_graph(), load_labels(), load_report() (+22 more)

### Community 20 - "Graph Building & Merging"
Cohesion: 0.15
Nodes (27): build(), build_from_json(), build_merge(), edge_data(), edge_datas(), graph_has_legacy_ids(), _infer_merge_root(), _norm_source_file() (+19 more)

### Community 21 - "File Slicing"
Cohesion: 0.11
Nodes (27): _best_cut(), bisect_slice(), expand_oversized_files(), FileSlice, is_splittable_text(), Path, Intra-file slicing for oversized text documents (#1369).  The extraction packe, Replace each oversized splittable-text file with a list of ``FileSlice``s. (+19 more)

### Community 22 - "Pascal & .NET Extraction"
Cohesion: 0.08
Nodes (27): extract_csproj(), extract_lazarus_package(), _extract_pascal_regex(), extract_sln(), extract_slnx(), _pascal_find_body(), _pascal_project_root(), _pascal_resolve_class() (+19 more)

### Community 23 - "Backend Extraction"
Cohesion: 0.10
Nodes (27): _backend_env_keys(), _backend_supports_vision(), _build_image_refs(), detect_backend(), extract_files_direct(), _extract_with_adaptive_retry(), _file_to_text(), _format_backend_env_keys() (+19 more)

### Community 24 - "Security & IP Blocking"
Cohesion: 0.10
Nodes (23): IPv4Address, IPv6Address, OpenerDirector, _build_opener(), _ip_is_blocked(), _NoFileRedirectHandler, Raise ValueError if *url* is not http or https, or targets a private/internal IP, Resolve *host* once and return (family, validated_ip) for the first     address (+15 more)

### Community 25 - "SCIP Ingestion"
Cohesion: 0.14
Nodes (24): _build_scip_metadata(), _coerce_str(), _emit_relationships(), _emit_symbol_node(), _first_occurrence_line(), ingest_scip_json(), _is_true(), _make_scip_node_id() (+16 more)

### Community 26 - "Mermaid Graph Generation"
Cohesion: 0.11
Nodes (24): generate_overview_graph(), generate_section_flowchart(), group_nodes_by_file(), mermaid_class_defs(), mermaid_init(), mermaid_section_id(), node_kind(), node_label() (+16 more)

### Community 27 - "File Detection & Classification"
Cohesion: 0.14
Nodes (23): _auto_follow_symlinks(), classify_file(), _could_contain_included_path(), FileType, _generic_keyword_hit(), _is_included(), _is_sensitive(), _looks_like_paper() (+15 more)

### Community 28 - "Platform Installation"
Cohesion: 0.12
Nodes (24): _canonical_platform(), _copy_skill_file(), _cursor_install(), _devin_rules_install(), gemini_install(), install(), _kiro_install(), _packaged_skill_refs_dir() (+16 more)

### Community 29 - "Section & Community Labeling"
Cohesion: 0.11
Nodes (22): build_community_index(), build_section_node_map(), _community_text(), derive_sections_from_communities(), detect_lang(), generate_header(), generate_nav(), _keyword_score() (+14 more)

### Community 30 - "Extraction Diagnostics"
Cohesion: 0.19
Nodes (22): _canonical_edge(), _count_extra(), diagnose_extraction(), diagnose_file(), _edge_list(), _exact_signature(), format_diagnostic_json(), format_diagnostic_report() (+14 more)

### Community 31 - "Webpage Ingestion"
Cohesion: 0.16
Nodes (22): _detect_url_type(), _download_binary(), _fetch_arxiv(), _fetch_html(), _fetch_tweet(), _fetch_webpage(), _html_to_markdown(), ingest() (+14 more)

### Community 32 - "Global Graph Management"
Cohesion: 0.17
Nodes (20): prune_repo_from_graph(), Remove all nodes tagged with repo_tag from G in-place. Returns count removed., _file_hash(), global_add(), global_list(), global_path(), global_remove(), _load_global_graph() (+12 more)

### Community 33 - "Flow Chain & Cards"
Cohesion: 0.12
Nodes (21): derive_flow_chain(), edge_score(), generate_overview_cards(), node_degree_scores(), node_importance(), preferred_edges(), Counter, Aggregate inter-section edge counts and relation names. (+13 more)

### Community 34 - "Blade/Elixir/Razor Extractors"
Cohesion: 0.10
Nodes (17): _make_id(), extract_blade(), Path, Laravel Blade template extractor. Moved verbatim from graphify/extract.py., Extract @include, <livewire:> components, and wire:click bindings from Blade tem, extract_elixir(), Path, Elixir extractor. Moved verbatim from graphify/extract.py. (+9 more)

### Community 35 - "Section Card Generation"
Cohesion: 0.13
Nodes (20): _describe_node(), format_node_refs(), generate_call_table_rows(), generate_section_cards(), generate_section_intro(), is_zh(), pick_text(), Render node references as readable labels instead of internal IDs. (+12 more)

### Community 36 - "Community Detection"
Cohesion: 0.16
Nodes (19): cluster(), cohesion_score(), community_member_sigs(), label_communities_by_hub(), _partition(), Graph, Community detection on NetworkX graphs. Uses Leiden (graspologic) if available,, Per-community membership fingerprints: ``{cid: sha256(sorted member ids)}``. (+11 more)

### Community 37 - "Cross-File Call Resolution"
Cohesion: 0.13
Nodes (19): _is_type_like_definition(), Resolve cross-file Swift member calls (``recv.method()``) to the real     defin, Resolve cross-file Python qualified class-method calls (``ClassName.method()``), Resolve cross-file TS/JS member calls via constructor-injection type tables (#13, Resolve cross-file C++ member calls (``f.bar()``, ``f->bar()``,     ``Foo::bar(, Resolve C# member calls (``recv.Method()``) to the receiver's declared type, Resolve cross-file Objective-C message sends (``[recv sel]``) to the real     d, _resolve_cpp_member_calls() (+11 more)

### Community 38 - "CLI & Kilo Plugin"
Cohesion: 0.15
Nodes (19): _check_skill_version(), _install_kilo_plugin(), _kilo_config_path(), _kilo_config_write_path(), _kilo_uninstall(), _kilo_uninstall_global(), _load_json_like(), graphify CLI - `graphify install` sets up the Claude Code skill. (+11 more)

### Community 39 - "Package Manifest Extraction"
Cohesion: 0.13
Nodes (17): _coerce_deps(), extract_package_manifest(), is_package_manifest_path(), _parse_apm(), _parse_apm_fallback(), _parse_pyproject(), _pep508_name(), _pkg_id() (+9 more)

### Community 40 - "File Ignoring & VCS"
Cohesion: 0.15
Nodes (19): detect(), _find_vcs_root(), _is_ignored(), _is_noise_dir(), _load_graphifyignore(), _load_graphifyinclude(), _parse_gitignore_line(), True when ``path`` resolves to a target inside ``root``. (+11 more)

### Community 41 - "Claude/Codebuddy Setup"
Cohesion: 0.14
Nodes (18): _always_on(), claude_install(), _claude_pretooluse_hooks(), codebuddy_install(), __getattr__(), _install_claude_hook(), _install_codebuddy_hook(), _install_skill_references() (+10 more)

### Community 42 - "MCP Config Extraction"
Cohesion: 0.18
Nodes (17): _add_edge(), _add_node(), _detect_package_from_args(), _emit_server(), extract_mcp_config(), is_mcp_config_path(), Any, Path (+9 more)

### Community 43 - "Main CLI & Repo Cloning"
Cohesion: 0.14
Nodes (13): _clone_repo(), _default_graph_path(), _enforce_graph_size_cap_or_exit(), main(), _print_install_usage(), Remove graphify VS Code Copilot Chat skill and .github/copilot-instructions.md s, Reject oversized graph files before parsing (CLI exit-on-fail flavor).      De, Shell-agnostic PreToolUse guard (#522).      Reads the tool-call JSON from std (+5 more)

### Community 44 - "Affected Node Analysis"
Cohesion: 0.29
Nodes (14): affected_nodes(), AffectedHit, _bare_name(), format_affected(), _format_location(), load_graph(), _node_label(), _normalize_label() (+6 more)

### Community 45 - "Semantic Cleanup"
Cohesion: 0.19
Nodes (14): _normalize_hyperedge_members(), Canonicalize a hyperedge's member list onto the `nodes` key, in place.      If, _append_rationale_attr(), _is_sentence_like_rationale_label(), load_validated_semantic_fragment(), Path, Load and validate a semantic chunk, rejecting oversize files before parsing., Clean up a semantic extraction fragment in-place.      Operations:     1. Rem (+6 more)

### Community 46 - "Google Workspace Export"
Cohesion: 0.24
Nodes (14): convert_google_workspace_file(), _extract_file_id_from_url(), _extract_resource_key(), Any, Path, Optional Google Workspace shortcut export support.  Google Drive for desktop s, Export a Google Workspace shortcut to a Markdown sidecar.      Returns the con, Extract a Drive file ID from common Google Docs/Drive URL shapes. (+6 more)

### Community 47 - "Vision Image Handling"
Cohesion: 0.17
Nodes (13): _anthropic_content(), _bedrock_content(), _image_notes(), _ImageRef, _openai_content(), A single image destined for a vision request.      `raw` is None when the imag, Return refs with pixel data dropped (for non-vision backends)., Text block listing the images so the model emits one node per image.      Alwa (+5 more)

### Community 48 - "Audio Transcription"
Cohesion: 0.21
Nodes (14): build_whisper_prompt(), download_audio(), _get_whisper(), _get_yt_dlp(), is_url(), _model_name(), Path, Transcribe a video/audio file or URL to a .txt transcript.      If video_path (+6 more)

### Community 49 - "Token Reduction Benchmark"
Cohesion: 0.20
Nodes (13): _estimate_tokens(), _hr(), print_benchmark(), Graph, _query_subgraph_tokens(), Token-reduction benchmark - measures how much context graphify saves vs naive fu, Print a human-readable benchmark report., Return unicode_char if stdout can encode it, else ascii_fallback.      Windows (+5 more)

### Community 50 - "Wiki Generation"
Cohesion: 0.26
Nodes (13): _community_article(), _cross_community_links(), _god_node_article(), _index_md(), _md_link(), Graph, Path, Make a label safe for use as a filename across platforms.      Substitutes cha (+5 more)

### Community 51 - "Office File Conversion"
Cohesion: 0.19
Nodes (13): convert_office_file(), count_words(), docx_to_markdown(), extract_pdf_text(), _file_within_size_cap(), Extract plain text from a PDF file using pypdf., Convert a .docx file to markdown text using python-docx., Convert an .xlsx file to markdown text using openpyxl. (+5 more)

### Community 52 - "Agents & AMP Installation"
Cohesion: 0.17
Nodes (12): _agents_install(), _agents_platform_install(), _amp_install(), _amp_legacy_cleanup(), _install_opencode_plugin(), _kilo_install(), Write graphify.js plugin and register it in opencode.json., Write the graphify section to the local AGENTS.md for always-on platforms. (+4 more)

### Community 53 - "Graph Reconciliation"
Cohesion: 0.38
Nodes (4): Resolve source_file values across current and legacy graph roots., Merge fresh extraction with preserved graph entries and evict stale sources., _reconcile_existing_graph(), _StoredSourcePaths

### Community 54 - "C# Cross-File Resolution"
Cohesion: 0.29
Nodes (9): _build_csharp_type_def_index(), Path, C# cross-file resolution.  The config-driven C# *extractor* (``extract_csharp`, Arbitrate all C# ``inherits``/``implements``/``references`` targets.      The, Return deterministic ``(namespace, name) -> node_id`` C# type definitions., Re-point resolvable C# ``using`` import edges to canonical internal nodes., _resolve_cross_file_csharp_imports(), _resolve_csharp_type_references() (+1 more)

### Community 55 - "Metadata Sanitization"
Cohesion: 0.33
Nodes (7): Any, Return a control-character-free, HTML-escaped, bounded string., Sanitize a metadata value while preserving simple JSON-compatible types., Sanitize metadata keys and values before graph export.      Metadata is less c, sanitize_metadata(), _sanitize_metadata_string(), _sanitize_metadata_value()

### Community 56 - "Tree HTML Generation"
Cohesion: 0.38
Nodes (9): build_tree(), _common_root(), emit_html(), _make_truncation_leaf(), Any, Path, tree_html — emit a D3 v7 collapsible-tree HTML view of a graph.  A self-contai, Build a ``{name, total_count, children}`` hierarchy.      Each leaf is either (+1 more)

### Community 57 - "Node/Edge Normalization"
Cohesion: 0.29
Nodes (8): endpoint_id(), first_present(), normalize_edge(), normalize_node(), Return the first non-empty value for any candidate key., Normalize edge endpoints that may be strings or node-like objects., Normalize a graphify node across common graph.json schema variants., Normalize graphify edges while preserving original fields.

### Community 58 - "Cargo Workspace Introspection"
Cohesion: 0.46
Nodes (7): introspect_cargo(), _load_toml(), _member_manifest_paths(), Any, Path, Cargo manifest introspection for workspace-internal crate dependencies., Return crate nodes and internal dependency edges from Cargo manifests.

### Community 59 - "Incremental Detection"
Cohesion: 0.32
Nodes (8): detect_incremental(), _md5_file(), _os_path(), r"""Return an OS path string safe for open()/stat() on Windows long paths., MD5 of file contents streamed in 64KB chunks — for change detection only., Stat + MD5 a single file; returns None on OSError (e.g. deleted mid-run)., Like detect(), but returns only new or modified files since the last run., _stat_and_hash()

### Community 60 - "Manifest Management"
Cohesion: 0.25
Nodes (8): load_manifest(), Return ``key`` as a forward-slash relative path from ``root``.      Keys outsi, Inverse of :func:`_to_relative_for_storage`.      Re-anchor a stored key again, Load the manifest from a previous run. Returns {} on any error.      When ``ro, Save current file mtimes + content hashes for change detection.      kind="ast, save_manifest(), _to_absolute_from_storage(), _to_relative_for_storage()

### Community 61 - "ObjC/C++ Extractors"
Cohesion: 0.25
Nodes (8): _cpp_declarator_name(), _cpp_local_var_types(), extract_objc(), _objc_local_var_types(), Extract interfaces, implementations, protocols, methods, and imports from .m/.mm, Return the bare variable name from a C++ declaration declarator, unwrapping, Collect ``var -> ClassName`` from local variable declarations in a C++     func, Collect ``var -> ClassName`` from ObjC local declarations (``Foo *f = ...;``)

### Community 62 - "JS/TS Import Analysis"
Cohesion: 0.12
Nodes (17): _dynamic_import_js(), _find_require_call(), _import_js(), _js_collect_pattern_idents(), _js_extra_walk(), _js_local_bound_names(), _js_member_assignment_target(), Collect binding identifier names from a JS/TS pattern (a parameter, or a     de (+9 more)

### Community 63 - "Gemini/Codex Hooks"
Cohesion: 0.29
Nodes (7): _gemini_hook(), _install_codex_hook(), _install_gemini_hook(), Return the absolute path to the graphify executable.      Falls back to bare ', Add graphify PreToolUse hook to .codex/hooks.json., Gemini CLI BeforeTool hook, resolved to a shell-agnostic `graphify` call., _resolve_graphify_exe()

### Community 64 - "Output Path Configuration"
Cohesion: 0.33
Nodes (6): default_graph_json(), out_path(), Path, Single source of truth for the graphify output-directory name.  The output dir, A path inside the configured output dir, e.g. ``out_path("cache")``.      ``Pa, Default ``graph.json`` path under the configured output dir.      The package-

### Community 65 - "Section Normalization"
Cohesion: 0.33
Nodes (6): html_anchor_id(), normalize_communities(), normalize_sections(), Generate a stable, unique HTML anchor ID., Normalize section community lists from JSON or simple strings., Ensure sections have safe unique IDs and an overview section first.

### Community 66 - "Label Humanization"
Cohesion: 0.33
Nodes (6): humanize_label(), node_display_name(), Readable node label for tables and summaries., Truncate without splitting Mermaid syntax., Convert graph labels into short labels people can scan in a diagram., truncate_text()

### Community 68 - "TS Decorator Analysis"
Cohesion: 0.33
Nodes (6): Name of a `method_definition`, matching the id the function-types branch     bu, Collect `decorator` nodes under `node` (e.g. parameter decorators inside a, Emit `references` edges (context="decorator") from a class and its members, _ts_descendant_decorators(), _ts_emit_decorator_edges(), _ts_method_name()

### Community 69 - "LLM Call Utilities"
Cohesion: 0.11
Nodes (20): _azure_client(), _bedrock_inference_config(), _call_llm(), _claude_cli_envelope(), _default_model_for_backend(), _model_requires_default_temperature(), _no_window_kwargs(), Parse the JSON returned by `claude -p --output-format json`.      Older Claude (+12 more)

### Community 70 - "Language Configuration"
Cohesion: 0.40
Nodes (5): _find_body(), LanguageConfig, Get the name from a node using config.name_field, falling back to child types., Find the body node using config.body_field, falling back to child types., _resolve_name()

### Community 71 - "PostgreSQL Introspection"
Cohesion: 0.50
Nodes (4): introspect_postgres(), _quote_ident(), Connect to PostgreSQL, reconstruct DDL, and extract via extract_sql()., Double-quote a PostgreSQL identifier, escaping embedded double-quotes.

### Community 72 - "Extraction Validation"
Cohesion: 0.50
Nodes (4): assert_valid(), Validate an extraction JSON dict against the graphify schema.     Returns a lis, Raise ValueError with all errors if extraction is invalid., validate_extraction()

### Community 73 - "Label Deduplication"
Cohesion: 0.50
Nodes (4): deduplicate_by_label(), _norm_label(), Canonical dedup key — Unicode-aware, preserves CJK/word characters., Merge nodes that share a normalised label, rewriting edge references.      Pre

### Community 74 - "Environment Command Parsing"
Cohesion: 0.50
Nodes (4): _env_command_args(), Re-tokenize an `env -S`/`--split-string` packed command, prepending the     ope, Strip leading env(1) options and var assignments, return the trailing     comma, _split_env_s()

### Community 75 - "Lua Import Resolution"
Cohesion: 0.50
Nodes (4): _import_lua(), Resolve a Lua require() module name to a node id.      Lua module names use do, Extract require('module') from Lua variable_declaration nodes., _resolve_lua_import_target()

### Community 76 - "Batch Community Labeling"
Cohesion: 0.33
Nodes (6): _label_batch_with_retry(), _parse_label_response(), Parse the backend's JSON ``{cid: name}`` reply. Raises on non-JSON or a     non, Label a batch of communities, splitting in half and retrying on parse failure., Honour GRAPHIFY_MAX_OUTPUT_TOKENS env var override, else use backend default., _resolve_max_tokens()

### Community 77 - "Swift Pre-Scan"
Cohesion: 0.50
Nodes (4): Return the leading kind token for a Swift class_declaration: class/struct/enum/e, Pre-scan a Swift compilation unit and return (protocol_names, class_like_names)., _swift_declaration_keyword(), _swift_pre_scan()

### Community 78 - "Antigravity Installation"
Cohesion: 0.50
Nodes (4): _antigravity_finalize(), _antigravity_install(), Write Antigravity's always-on layer next to an installed skill.      Injects t, Install graphify for Google Antigravity (global skill + .agents/rules + .agents/

### Community 80 - "Graph Path Validation"
Cohesion: 0.67
Nodes (3): Path, Resolve *path* and verify it stays inside *base*.      *base* defaults to the, validate_graph_path()

### Community 87 - "Python Type Ref Collection"
Cohesion: 0.50
Nodes (4): _python_collect_param_refs(), _python_collect_type_refs(), Collect type refs from each typed parameter under a `parameters` node., Walk a Python type annotation; append (name, role) where role is 'type' or 'gene

## Knowledge Gaps
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `main()` connect `Main CLI & Repo Cloning` to `API Server & Sanitization`, `PR Impact Analysis`, `Export & Cypher`, `Platform Uninstallation`, `Graph Analysis`, `File Watching & Updates`, `Cache Management`, `LLM Community Labeling`, `Graph Building & Merging`, `Backend Extraction`, `Platform Installation`, `Extraction Diagnostics`, `Global Graph Management`, `Community Detection`, `CLI & Kilo Plugin`, `Claude/Codebuddy Setup`, `Affected Node Analysis`, `Token Reduction Benchmark`, `Agents & AMP Installation`, `Tree HTML Generation`, `Cargo Workspace Introspection`, `PostgreSQL Introspection`, `Antigravity Installation`?**
  _High betweenness centrality (0.350) - this node is a cross-community bridge._
- **Why does `_rebuild_code()` connect `File Watching & Updates` to `Global Graph Management`, `Community Detection`, `File Ignoring & VCS`, `Export & Cypher`, `Extraction & Disambiguation`, `Main CLI & Repo Cloning`, `Graph Analysis`, `Callflow HTML Generation`, `Graph Building & Merging`, `Graph Reconciliation`, `Manifest Management`?**
  _High betweenness centrality (0.315) - this node is a cross-community bridge._
- **Why does `extract()` connect `Extraction & Disambiguation` to `Language Extractors`, `File Stem & Extraction`, `Symbol Resolution Augmentation`, `JS Symbol Resolution`, `Symbol Disambiguation`, `File Watching & Updates`, `Cache Management`, `C# Cross-File Resolution`?**
  _High betweenness centrality (0.116) - this node is a cross-community bridge._
- **Are the 39 inferred relationships involving `main()` (e.g. with `format_affected()` and `god_nodes()`) actually correct?**
  _`main()` has 39 INFERRED edges - model-reasoned connections that need verification._
- **Are the 76 inferred relationships involving `_read_text()` (e.g. with `_c_collect_type_refs()` and `_collect_js_symbol_resolution_facts()`) actually correct?**
  _`_read_text()` has 76 INFERRED edges - model-reasoned connections that need verification._
- **What connects `graphify - extract · build · cluster · analyze · report.`, `graphify CLI - `graphify install` sets up the Claude Code skill.`, `Read a packaged always-on instruction block from graphify/always_on/.      The` to the rest of the system?**
  _716 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Language Extractors` be split into smaller, more focused modules?**
  _Cohesion score 0.04460093896713615 - nodes in this community are weakly interconnected._