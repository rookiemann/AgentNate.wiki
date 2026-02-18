## 24. Tools Reference

AgentNate provides **187+ tools** organized into 19 categories. Each tool is a discrete function the agent can call to interact with external systems, execute code, manage infrastructure, or produce creative output.

### Model Management (8 tools)
*List, load, unload models and manage presets across all providers.*

`list_available_models`, `list_loaded_models`, `load_model`, `unload_model`, `get_model_status`, `list_model_presets`, `save_model_preset`, `load_from_preset`

### System Status (6 tools)
*GPU health, provider connectivity, system diagnostics, and guided setup.*

`get_gpu_status`, `get_system_health`, `get_provider_status`, `get_full_status`, `quick_setup`, `suggest_actions`

### Workflow Automation (19 tools)
*Build, deploy, and manage n8n workflows. Create credentials, trigger webhooks, manage variables.*

`describe_node`, `list_credentials`, `build_workflow`, `deploy_workflow`, `list_workflows`, `delete_workflow`, `delete_all_workflows`, `describe_credential_types`, `create_credential`, `update_credential`, `delete_credential`, `list_executions`, `get_execution_result`, `update_workflow`, `activate_workflow`, `deactivate_workflow`, `trigger_webhook`, `set_variable`, `list_variables`, `flash_workflow`

### n8n Instances (4 tools)
*Spawn, stop, and manage n8n process instances.*

`spawn_n8n`, `stop_n8n`, `list_n8n_instances`, `get_n8n_status`

### Web & Browser (13 tools)
*Web search (DuckDuckGo, Google, Serper), URL fetching, and full browser automation (open, click, type, scroll, screenshot, extract).*

`web_search`, `google_search`, `serper_search`, `duckduckgo_search`, `fetch_url`, `browser_open`, `browser_screenshot`, `browser_click`, `browser_type`, `browser_extract`, `browser_get_text`, `browser_scroll`, `browser_close`

### File Operations (9 tools)
*Read, write, list, search, and manage files on the local filesystem.*

`read_file`, `write_file`, `list_directory`, `search_files`, `search_content`, `file_info`, `delete_file`, `move_file`, `copy_file`

### Code Execution (4 tools)
*Execute code in the embedded Python environment, Node.js, system shell, or PowerShell.*

`run_python`, `run_javascript`, `run_shell`, `run_powershell`

### Communication (5 tools)
*Send messages to Discord, Slack, email, Telegram, or arbitrary webhooks.*

`send_discord`, `send_slack`, `send_email`, `send_telegram`, `send_webhook`

### Data & APIs (5 tools)
*HTTP requests, JSON/HTML parsing, data format conversion, and SQL database queries.*

`http_request`, `parse_json`, `parse_html`, `convert_data`, `database_query`

### Utilities (8 tools)
*Date/time, math calculations, UUID generation, encoding/decoding, hashing, regex, text transforms, random strings.*

`get_datetime`, `calculate`, `generate_uuid`, `encode_decode`, `hash_text`, `regex_match`, `text_transform`, `random_string`

### Vision & Images (6 tools)
*Analyze images, capture screenshots, OCR text extraction, UI element detection, and image comparison.*

`analyze_image`, `analyze_screenshot`, `extract_text_from_image`, `describe_ui`, `compare_images`, `find_element`

### Codebase Guide (11 tools)
*Explore and understand the AgentNate codebase: scan files, explain features, query the manifest index.*

`scan_codebase`, `explain_file`, `find_feature`, `get_architecture`, `list_api_endpoints`, `list_tools`, `explain_concept`, `get_capabilities`, `get_quick_start`, `generate_manifest`, `query_codebase`

### ComfyUI Creative Engine (36 tools)
*Full ComfyUI lifecycle: installation, instance management, model discovery and download, custom nodes, workflow building from templates (image, video, upscaling, inpainting, ControlNet), generation submission, result polling, gallery search, input pipeline.*

`comfyui_status`, `comfyui_install`, `comfyui_start_api`, `comfyui_stop_api`, `comfyui_list_instances`, `comfyui_add_instance`, `comfyui_start_instance`, `comfyui_stop_instance`, `comfyui_list_models`, `comfyui_search_models`, `comfyui_download_model`, `comfyui_job_status`, `comfyui_await_job`, `comfyui_generate_image`, `comfyui_get_result`, `comfyui_install_nodes`, `comfyui_describe_nodes`, `comfyui_build_workflow`, `comfyui_execute_workflow`, `comfyui_search_generations`, `comfyui_prepare_input`, `comfyui_list_node_packs`, `comfyui_list_installed_nodes`, `comfyui_update_nodes`, `comfyui_remove_node`, `comfyui_remove_instance`, `comfyui_start_all_instances`, `comfyui_stop_all_instances`, `comfyui_model_categories`, `comfyui_get_settings`, `comfyui_update_settings`, `comfyui_update_comfyui`, `comfyui_purge`, `comfyui_manage_external`, `comfyui_list_gpus`, `comfyui_list_templates`, `comfyui_analyze_workflow`

### ComfyUI Instance Pool (4 tools)
*Multi-instance routing by model affinity, load balancing by queue depth, batch distribution, and auto-provisioning.*

`comfyui_pool_status`, `comfyui_pool_generate`, `comfyui_pool_batch`, `comfyui_pool_results`

### Sub-Agent Spawning (12 tools)
*Spawn parallel sub-agents with persona/model routing, persistent memory (remember/recall), interactive prompts (ask_user), and workflow bridge generation.*

`spawn_agent`, `check_agents`, `get_agent_result`, `remember`, `recall`, `ask_user`, `list_routing_presets`, `save_routing_preset`, `activate_routing`, `recommend_routing`, `provision_models`, `generate_preset_workflow`

### n8n Marketplace (4 tools)
*Search the official n8n community marketplace, inspect workflows for credential needs, configure and deploy.*

`search_marketplace`, `get_marketplace_workflow`, `inspect_workflow`, `configure_workflow`

### Text-to-Speech (12 tools)
*TTS server lifecycle, model environment/weights management, voice listing, speech generation across 10 models.*

`tts_status`, `tts_start_server`, `tts_stop_server`, `tts_list_models`, `tts_list_workers`, `tts_load_model`, `tts_unload_model`, `tts_generate`, `tts_list_voices`, `tts_get_model_info`, `tts_install_env`, `tts_download_weights`

### Music Generation (12 tools)
*Music server lifecycle, model installation, generation with presets across 8 models (lyrics-to-song and prompt-to-music).*

`music_status`, `music_start_server`, `music_stop_server`, `music_list_models`, `music_list_workers`, `music_load_model`, `music_unload_model`, `music_generate`, `music_get_presets`, `music_install_model`, `music_install_status`, `music_list_outputs`

### GGUF Model Download (5 tools)
*Search HuggingFace for GGUF models, list available quantizations, download with resume support, and monitor progress.*

`gguf_search`, `gguf_list_files`, `gguf_download`, `gguf_download_status`, `gguf_cancel_download`

---
