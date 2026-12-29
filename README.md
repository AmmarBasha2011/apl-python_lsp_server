Last updated: 2026-12-04

# مكتبة python_lsp_server للغة APL

مكتبة pylsp للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pylsp`.

## التثبيت

```
عمار مكتبة تحميل python_lsp_server
```

أو من داخل مشروعك:

```apl
استورد pylsp
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pylsp`، فلازم تكون متسطبة:

```
pip install python-lsp-server
```

## الكلمات اللي بتضيفها

**247 عنصراً عربياً** (الدوال: 220، الثوابت: 27).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيلسب_إعداد_إعداد_إعداد` | `pylsp.config.config.Config` | دالة |
| `بيلسب_إعداد_إعداد_إعداد_بلوجين_سيتينجس` | `pylsp.config.config.Config.plugin_settings` | دالة |
| `بيلسب_إعداد_إعداد_إعداد_جد_بارينتس` | `pylsp.config.config.Config.find_parents` | دالة |
| `بيلسب_إعداد_إعداد_إعداد_حدّث` | `pylsp.config.config.Config.update` | دالة |
| `بيلسب_إعداد_إعداد_إعداد_سيتينجس` | `pylsp.config.config.Config.settings` | دالة |
| `بيلسب_إعداد_إعداد_بلوجين_ماناجير` | `pylsp.config.config.PluginManager` | دالة |
| `بيلسب_إعداد_بيكوديستيل_كونف_بي_كود_ستيل_إعداد` | `pylsp.config.pycodestyle_conf.PyCodeStyleConfig` | دالة |
| `بيلسب_إعداد_بيكوديستيل_كونف_بي_كود_ستيل_إعداد_بروجيكت_إعداد` | `pylsp.config.pycodestyle_conf.PyCodeStyleConfig.project_config` | دالة |
| `بيلسب_إعداد_بيكوديستيل_كونف_بي_كود_ستيل_إعداد_وسير_إعداد` | `pylsp.config.pycodestyle_conf.PyCodeStyleConfig.user_config` | دالة |
| `بيلسب_إعداد_ساورك_إعداد_ساورك` | `pylsp.config.source.ConfigSource` | دالة |
| `بيلسب_إعداد_ساورك_إعداد_ساورك_اقرأ_إعداد_فروم_فيليس` | `pylsp.config.source.ConfigSource.read_config_from_files` | دالة |
| `بيلسب_إعداد_ساورك_إعداد_ساورك_بارس_إعداد` | `pylsp.config.source.ConfigSource.parse_config` | دالة |
| `بيلسب_إعداد_ساورك_إعداد_ساورك_بروجيكت_إعداد` | `pylsp.config.source.ConfigSource.project_config` | دالة |
| `بيلسب_إعداد_ساورك_إعداد_ساورك_وسير_إعداد` | `pylsp.config.source.ConfigSource.user_config` | دالة |
| `بيلسب_إعداد_فلاك_8_كونف_فلاك_8_إعداد` | `pylsp.config.flake8_conf.Flake8Config` | دالة |
| `بيلسب_إعداد_فلاك_8_كونف_فلاك_8_إعداد_بروجيكت_إعداد` | `pylsp.config.flake8_conf.Flake8Config.project_config` | دالة |
| `بيلسب_إعداد_فلاك_8_كونف_فلاك_8_إعداد_وسير_إعداد` | `pylsp.config.flake8_conf.Flake8Config.user_config` | دالة |
| `بيلسب_بلوجينس_اوتوبيب_8_فورمات_بيلسب_فورمات_دوكومينت` | `pylsp.plugins.autopep8_format.pylsp_format_document` | دالة |
| `بيلسب_بلوجينس_اوتوبيب_8_فورمات_بيلسب_فورمات_مدى` | `pylsp.plugins.autopep8_format.pylsp_format_range` | دالة |
| `بيلسب_بلوجينس_بريلود_يمبورتس_بيلسب_سيتينجس` | `pylsp.plugins.preload_imports.pylsp_settings` | دالة |
| `بيلسب_بلوجينس_بريلود_يمبورتس_بيلسب_ينيتياليز` | `pylsp.plugins.preload_imports.pylsp_initialize` | دالة |
| `بيلسب_بلوجينس_بيفلاكيس_لينت_بيفلاكيس_دياجنوستيك_ريبورت` | `pylsp.plugins.pyflakes_lint.PyflakesDiagnosticReport` | دالة |
| `بيلسب_بلوجينس_بيفلاكيس_لينت_بيفلاكيس_دياجنوستيك_ريبورت_سينتاكس_خطأ` | `pylsp.plugins.pyflakes_lint.PyflakesDiagnosticReport.syntaxError` | دالة |
| `بيلسب_بلوجينس_بيفلاكيس_لينت_بيفلاكيس_دياجنوستيك_ريبورت_فلاك` | `pylsp.plugins.pyflakes_lint.PyflakesDiagnosticReport.flake` | دالة |
| `بيلسب_بلوجينس_بيفلاكيس_لينت_بيفلاكيس_دياجنوستيك_ريبورت_ونيكسبيكتيد_خطأ` | `pylsp.plugins.pyflakes_lint.PyflakesDiagnosticReport.unexpectedError` | دالة |
| `بيلسب_بلوجينس_بيفلاكيس_لينت_بيلسب_لينت` | `pylsp.plugins.pyflakes_lint.pylsp_lint` | دالة |
| `بيلسب_بلوجينس_بيكوديستيل_لينت_بي_كود_ستيل_دياجنوستيك_ريبورت` | `pylsp.plugins.pycodestyle_lint.PyCodeStyleDiagnosticReport` | دالة |
| `بيلسب_بلوجينس_بيكوديستيل_لينت_بي_كود_ستيل_دياجنوستيك_ريبورت_خطأ` | `pylsp.plugins.pycodestyle_lint.PyCodeStyleDiagnosticReport.error` | دالة |
| `بيلسب_بلوجينس_بيكوديستيل_لينت_بيلسب_لينت` | `pylsp.plugins.pycodestyle_lint.pylsp_lint` | دالة |
| `بيلسب_بلوجينس_بيلينت_لينت_بويلد_ارجس_ستديو` | `pylsp.plugins.pylint_lint.build_args_stdio` | دالة |
| `بيلسب_بلوجينس_بيلينت_لينت_بيلسب_سيتينجس` | `pylsp.plugins.pylint_lint.pylsp_settings` | دالة |
| `بيلسب_بلوجينس_بيلينت_لينت_بيلسب_لينت` | `pylsp.plugins.pylint_lint.pylsp_lint` | دالة |
| `بيلسب_بلوجينس_بيلينت_لينت_بيلينت_لينت_ستدين` | `pylsp.plugins.pylint_lint.pylint_lint_stdin` | دالة |
| `بيلسب_بلوجينس_بيلينت_لينت_بيلينت_لينتير` | `pylsp.plugins.pylint_lint.PylintLinter` | دالة |
| `بيلسب_بلوجينس_بيلينت_لينت_بيلينت_لينتير_لينت` | `pylsp.plugins.pylint_lint.PylintLinter.lint` | دالة |
| `بيلسب_بلوجينس_جيدي_رينام_بيلسب_رينام` | `pylsp.plugins.jedi_rename.pylsp_rename` | دالة |
| `بيلسب_بلوجينس_جيدي_كومبليتيون_بيلسب_كومبليتيون_عنصر_ريسولف` | `pylsp.plugins.jedi_completion.pylsp_completion_item_resolve` | دالة |
| `بيلسب_بلوجينس_جيدي_كومبليتيون_بيلسب_كومبليتيونس` | `pylsp.plugins.jedi_completion.pylsp_completions` | دالة |
| `بيلسب_بلوجينس_جيدي_كومبليتيون_هل_استثناء_كلاس` | `pylsp.plugins.jedi_completion.is_exception_class` | دالة |
| `بيلسب_بلوجينس_جيدي_كومبليتيون_وس_سنيبيتس` | `pylsp.plugins.jedi_completion.use_snippets` | دالة |
| `بيلسب_بلوجينس_ديفينيتيون_بيلسب_ديفينيتيونس` | `pylsp.plugins.definition.pylsp_definitions` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_اوتويمبورت_ذاكرة_مؤقتة` | `pylsp.plugins.rope_autoimport.AutoimportCache` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_اوتويمبورت_ذاكرة_مؤقتة_ريلود_ذاكرة_مؤقتة` | `pylsp.plugins.rope_autoimport.AutoimportCache.reload_cache` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_اوتويمبورت_ذاكرة_مؤقتة_هل_بلوكيد` | `pylsp.plugins.rope_autoimport.AutoimportCache.is_blocked` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_بيلسب_دوكومينت_ديد_افتح` | `pylsp.plugins.rope_autoimport.pylsp_document_did_open` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_بيلسب_دوكومينت_ديد_ساف` | `pylsp.plugins.rope_autoimport.pylsp_document_did_save` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_بيلسب_سيتينجس` | `pylsp.plugins.rope_autoimport.pylsp_settings` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_بيلسب_كود_اكتيونس` | `pylsp.plugins.rope_autoimport.pylsp_code_actions` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_بيلسب_كومبليتيونس` | `pylsp.plugins.rope_autoimport.pylsp_completions` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_بيلسب_وركسباك_كونفيجوراتيون_تشانجيد` | `pylsp.plugins.rope_autoimport.pylsp_workspace_configuration_changed` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_بيلسب_ينيتياليز` | `pylsp.plugins.rope_autoimport.pylsp_initialize` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_جلب_اسم_ور_مودول` | `pylsp.plugins.rope_autoimport.get_name_or_module` | دالة |
| `بيلسب_بلوجينس_روب_اوتويمبورت_جلب_ناميس` | `pylsp.plugins.rope_autoimport.get_names` | دالة |
| `بيلسب_بلوجينس_روب_كومبليتيون_بيلسب_سيتينجس` | `pylsp.plugins.rope_completion.pylsp_settings` | دالة |
| `بيلسب_بلوجينس_روب_كومبليتيون_بيلسب_كومبليتيون_عنصر_ريسولف` | `pylsp.plugins.rope_completion.pylsp_completion_item_resolve` | دالة |
| `بيلسب_بلوجينس_روب_كومبليتيون_بيلسب_كومبليتيونس` | `pylsp.plugins.rope_completion.pylsp_completions` | دالة |
| `بيلسب_بلوجينس_ريفيرينسيس_بيلسب_ريفيرينسيس` | `pylsp.plugins.references.pylsp_references` | دالة |
| `بيلسب_بلوجينس_سيجناتور_بيلسب_سيجناتور_هيلب` | `pylsp.plugins.signature.pylsp_signature_help` | دالة |
| `بيلسب_بلوجينس_سيمبولس_بيلسب_دوكومينت_سيمبولس` | `pylsp.plugins.symbols.pylsp_document_symbols` | دالة |
| `بيلسب_بلوجينس_فلاك_8_لينت_بارس_ستداوت` | `pylsp.plugins.flake8_lint.parse_stdout` | دالة |
| `بيلسب_بلوجينس_فلاك_8_لينت_بويلد_ارجس` | `pylsp.plugins.flake8_lint.build_args` | دالة |
| `بيلسب_بلوجينس_فلاك_8_لينت_بيلسب_سيتينجس` | `pylsp.plugins.flake8_lint.pylsp_settings` | دالة |
| `بيلسب_بلوجينس_فلاك_8_لينت_بيلسب_لينت` | `pylsp.plugins.flake8_lint.pylsp_lint` | دالة |
| `بيلسب_بلوجينس_فلاك_8_لينت_شغّل_فلاك_8` | `pylsp.plugins.flake8_lint.run_flake8` | دالة |
| `بيلسب_بلوجينس_فولدينج_بيلسب_فولدينج_مدى` | `pylsp.plugins.folding.pylsp_folding_range` | دالة |
| `بيلسب_بلوجينس_مكاب_لينت_بيلسب_لينت` | `pylsp.plugins.mccabe_lint.pylsp_lint` | دالة |
| `بيلسب_بلوجينس_نوع_ديفينيتيون_بيلسب_نوع_ديفينيتيون` | `pylsp.plugins.type_definition.pylsp_type_definition` | دالة |
| `بيلسب_بلوجينس_نوع_ديفينيتيون_لسب_لوكاتيون` | `pylsp.plugins.type_definition.lsp_location` | دالة |
| `بيلسب_بلوجينس_هوفير_بيلسب_هوفير` | `pylsp.plugins.hover.pylsp_hover` | دالة |
| `بيلسب_بلوجينس_هيغليغت_بيلسب_دوكومينت_هيغليغت` | `pylsp.plugins.highlight.pylsp_document_highlight` | دالة |
| `بيلسب_بلوجينس_يابف_فورمات_بيلسب_فورمات_دوكومينت` | `pylsp.plugins.yapf_format.pylsp_format_document` | دالة |
| `بيلسب_بلوجينس_يابف_فورمات_بيلسب_فورمات_مدى` | `pylsp.plugins.yapf_format.pylsp_format_range` | دالة |
| `بيلسب_بلوجينس_يابف_فورمات_جلب_ستيل_إعداد` | `pylsp.plugins.yapf_format.get_style_config` | دالة |
| `بيلسب_بلوجينس_يابف_فورمات_ديف_إلى_نص_يديتس` | `pylsp.plugins.yapf_format.diff_to_text_edits` | دالة |
| `بيلسب_بلوجينس_يابف_فورمات_ينسور_يوف_جديد_سطر` | `pylsp.plugins.yapf_format.ensure_eof_new_line` | دالة |
| `بيلسب_بيثون_لسب_بدء_تكب_لانج_سيرفير` | `pylsp.python_lsp.start_tcp_lang_server` | دالة |
| `بيلسب_بيثون_لسب_بدء_وس_لانج_سيرفير` | `pylsp.python_lsp.start_ws_lang_server` | دالة |
| `بيلسب_بيثون_لسب_بدء_يو_لانج_سيرفير` | `pylsp.python_lsp.start_io_lang_server` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير` | `pylsp.python_lsp.PythonLSPServer` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_استهلك` | `pylsp.python_lsp.PythonLSPServer.consume` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_بدء` | `pylsp.python_lsp.PythonLSPServer.start` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_دوكومينت_ديد_ساف` | `pylsp.python_lsp.PythonLSPServer.document_did_save` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_دوكومينت_سيمبولس` | `pylsp.python_lsp.PythonLSPServer.document_symbols` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_ديفينيتيونس` | `pylsp.python_lsp.PythonLSPServer.definitions` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_ريفيرينسيس` | `pylsp.python_lsp.PythonLSPServer.references` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_رينام` | `pylsp.python_lsp.PythonLSPServer.rename` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_سيجناتور_هيلب` | `pylsp.python_lsp.PythonLSPServer.signature_help` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_فورمات_دوكومينت` | `pylsp.python_lsp.PythonLSPServer.format_document` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_فورمات_مدى` | `pylsp.python_lsp.PythonLSPServer.format_range` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_فولدينج` | `pylsp.python_lsp.PythonLSPServer.folding` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_كابابيليتيس` | `pylsp.python_lsp.PythonLSPServer.capabilities` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_كود_اكتيونس` | `pylsp.python_lsp.PythonLSPServer.code_actions` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_كود_لينس` | `pylsp.python_lsp.PythonLSPServer.code_lens` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_كومبليتيون_عنصر_ريسولف` | `pylsp.python_lsp.PythonLSPServer.completion_item_resolve` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_كومبليتيونس` | `pylsp.python_lsp.PythonLSPServer.completions` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_لينت` | `pylsp.python_lsp.PythonLSPServer.lint` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_شوتدون` | `pylsp.python_lsp.PythonLSPServer.m_shutdown` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_كومبليتيون_عنصر_ريسولف` | `pylsp.python_lsp.PythonLSPServer.m_completion_item__resolve` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_دوكومينت_سيمبول` | `pylsp.python_lsp.PythonLSPServer.m_text_document__document_symbol` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_دوكومينت_هيغليغت` | `pylsp.python_lsp.PythonLSPServer.m_text_document__document_highlight` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_ديد_أغلق` | `pylsp.python_lsp.PythonLSPServer.m_text_document__did_close` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_ديد_افتح` | `pylsp.python_lsp.PythonLSPServer.m_text_document__did_open` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_ديد_تشانج` | `pylsp.python_lsp.PythonLSPServer.m_text_document__did_change` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_ديد_ساف` | `pylsp.python_lsp.PythonLSPServer.m_text_document__did_save` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_ديفينيتيون` | `pylsp.python_lsp.PythonLSPServer.m_text_document__definition` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_ريفيرينسيس` | `pylsp.python_lsp.PythonLSPServer.m_text_document__references` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_رينام` | `pylsp.python_lsp.PythonLSPServer.m_text_document__rename` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_سيجناتور_هيلب` | `pylsp.python_lsp.PythonLSPServer.m_text_document__signature_help` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_فورماتينج` | `pylsp.python_lsp.PythonLSPServer.m_text_document__formatting` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_فولدينج_مدى` | `pylsp.python_lsp.PythonLSPServer.m_text_document__folding_range` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_كود_اكتيون` | `pylsp.python_lsp.PythonLSPServer.m_text_document__code_action` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_كود_لينس` | `pylsp.python_lsp.PythonLSPServer.m_text_document__code_lens` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_كومبليتيون` | `pylsp.python_lsp.PythonLSPServer.m_text_document__completion` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_مدى_فورماتينج` | `pylsp.python_lsp.PythonLSPServer.m_text_document__range_formatting` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_نوع_ديفينيتيون` | `pylsp.python_lsp.PythonLSPServer.m_text_document__type_definition` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نص_دوكومينت_هوفير` | `pylsp.python_lsp.PythonLSPServer.m_text_document__hover` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نوتيبوك_دوكومينت_ديد_أغلق` | `pylsp.python_lsp.PythonLSPServer.m_notebook_document__did_close` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نوتيبوك_دوكومينت_ديد_افتح` | `pylsp.python_lsp.PythonLSPServer.m_notebook_document__did_open` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_نوتيبوك_دوكومينت_ديد_تشانج` | `pylsp.python_lsp.PythonLSPServer.m_notebook_document__did_change` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_وركسباك_ديد_تشانج_كونفيجوراتيون` | `pylsp.python_lsp.PythonLSPServer.m_workspace__did_change_configuration` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_وركسباك_ديد_تشانج_واتشيد_فيليس` | `pylsp.python_lsp.PythonLSPServer.m_workspace__did_change_watched_files` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_وركسباك_ديد_تشانج_وركسباك_فولديرس` | `pylsp.python_lsp.PythonLSPServer.m_workspace__did_change_workspace_folders` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_وركسباك_يكسيكوت_كوماند` | `pylsp.python_lsp.PythonLSPServer.m_workspace__execute_command` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_يكسيت` | `pylsp.python_lsp.PythonLSPServer.m_exit` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_ينفاليد_ريكويست_بعد_شوتدون` | `pylsp.python_lsp.PythonLSPServer.m_invalid_request_after_shutdown` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_ينيتياليز` | `pylsp.python_lsp.PythonLSPServer.m_initialize` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_م_ينيتياليزيد` | `pylsp.python_lsp.PythonLSPServer.m_initialized` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_نوع_ديفينيتيون` | `pylsp.python_lsp.PythonLSPServer.type_definition` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_هوفير` | `pylsp.python_lsp.PythonLSPServer.hover` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_هيغليغت` | `pylsp.python_lsp.PythonLSPServer.highlight` | دالة |
| `بيلسب_بيثون_لسب_بيثون_LSP_سيرفير_يكسيكوت_كوماند` | `pylsp.python_lsp.PythonLSPServer.execute_command` | دالة |
| `بيلسب_بيثون_لسب_سطّح` | `pylsp.python_lsp.flatten` | دالة |
| `بيلسب_بيثون_لسب_ميرج` | `pylsp.python_lsp.merge` | دالة |
| `بيلسب_كونفيرت_فيرسيون_معلومات` | `pylsp.convert_version_info` | دالة |
| `بيلسب_لسب_أدرج_نص_فورمات` | `pylsp.lsp.InsertTextFormat` | دالة |
| `بيلسب_لسب_خطأ_كوديس` | `pylsp.lsp.ErrorCodes` | دالة |
| `بيلسب_لسب_دوكومينت_هيغليغت_كيند` | `pylsp.lsp.DocumentHighlightKind` | دالة |
| `بيلسب_لسب_دياجنوستيك_تاج` | `pylsp.lsp.DiagnosticTag` | دالة |
| `بيلسب_لسب_دياجنوستيك_سيفيريتي` | `pylsp.lsp.DiagnosticSeverity` | دالة |
| `بيلسب_لسب_سيمبول_كيند` | `pylsp.lsp.SymbolKind` | دالة |
| `بيلسب_لسب_كومبليتيون_عنصر_كيند` | `pylsp.lsp.CompletionItemKind` | دالة |
| `بيلسب_لسب_ميساج_نوع` | `pylsp.lsp.MessageType` | دالة |
| `بيلسب_لسب_نص_دوكومينت_تزامن_كيند` | `pylsp.lsp.TextDocumentSyncKind` | دالة |
| `بيلسب_لسب_نوتيبوك_سيل_كيند` | `pylsp.lsp.NotebookCellKind` | دالة |
| `بيلسب_نص_يديت_ابلي_نص_يديتس` | `pylsp.text_edit.apply_text_edits` | دالة |
| `بيلسب_نص_يديت_جلب_ويل_فورماتيد_مدى` | `pylsp.text_edit.get_well_formatted_range` | دالة |
| `بيلسب_نص_يديت_جلب_ويل_فورماتيد_يديت` | `pylsp.text_edit.get_well_formatted_edit` | دالة |
| `بيلسب_نص_يديت_كومبار_نص_يديتس` | `pylsp.text_edit.compare_text_edits` | دالة |
| `بيلسب_نص_يديت_ميرج_رتّب_نص_يديتس` | `pylsp.text_edit.merge_sort_text_edits` | دالة |
| `بيلسب_نص_يديت_وفير_لابينج_نص_يديت_استثناء` | `pylsp.text_edit.OverLappingTextEditException` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_دوكومينت_ديد_افتح` | `pylsp.hookspecs.pylsp_document_did_open` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_دوكومينت_ديد_ساف` | `pylsp.hookspecs.pylsp_document_did_save` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_دوكومينت_سيمبولس` | `pylsp.hookspecs.pylsp_document_symbols` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_دوكومينت_هيغليغت` | `pylsp.hookspecs.pylsp_document_highlight` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_ديسباتشيرس` | `pylsp.hookspecs.pylsp_dispatchers` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_ديفينيتيونس` | `pylsp.hookspecs.pylsp_definitions` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_ريفيرينسيس` | `pylsp.hookspecs.pylsp_references` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_رينام` | `pylsp.hookspecs.pylsp_rename` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_سيتينجس` | `pylsp.hookspecs.pylsp_settings` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_سيجناتور_هيلب` | `pylsp.hookspecs.pylsp_signature_help` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_شوتدون` | `pylsp.hookspecs.pylsp_shutdown` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_فورمات_دوكومينت` | `pylsp.hookspecs.pylsp_format_document` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_فورمات_مدى` | `pylsp.hookspecs.pylsp_format_range` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_فولدينج_مدى` | `pylsp.hookspecs.pylsp_folding_range` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_كود_اكتيونس` | `pylsp.hookspecs.pylsp_code_actions` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_كود_لينس` | `pylsp.hookspecs.pylsp_code_lens` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_كوماندس` | `pylsp.hookspecs.pylsp_commands` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_كومبليتيون_عنصر_ريسولف` | `pylsp.hookspecs.pylsp_completion_item_resolve` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_كومبليتيونس` | `pylsp.hookspecs.pylsp_completions` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_لينت` | `pylsp.hookspecs.pylsp_lint` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_نوع_ديفينيتيون` | `pylsp.hookspecs.pylsp_type_definition` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_هوفير` | `pylsp.hookspecs.pylsp_hover` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_وركسباك_كونفيجوراتيون_تشانجيد` | `pylsp.hookspecs.pylsp_workspace_configuration_changed` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_يكسبيريمينتال_كابابيليتيس` | `pylsp.hookspecs.pylsp_experimental_capabilities` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_يكسيكوت_كوماند` | `pylsp.hookspecs.pylsp_execute_command` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_ينيتياليز` | `pylsp.hookspecs.pylsp_initialize` | دالة |
| `بيلسب_هوكسبيكس_بيلسب_ينيتياليزيد` | `pylsp.hookspecs.pylsp_initialized` | دالة |
| `بيلسب_وركسباك_دوكومينت` | `pylsp.workspace.Document` | دالة |
| `بيلسب_وركسباك_دوكومينت_ابلي_تشانج` | `pylsp.workspace.Document.apply_change` | دالة |
| `بيلسب_وركسباك_دوكومينت_جلب_ينفيرومينت` | `pylsp.workspace.Document.get_enviroment` | دالة |
| `بيلسب_وركسباك_دوكومينت_جيدي_سكريبت` | `pylsp.workspace.Document.jedi_script` | دالة |
| `بيلسب_وركسباك_دوكومينت_جيدي_ناميس` | `pylsp.workspace.Document.jedi_names` | دالة |
| `بيلسب_وركسباك_دوكومينت_حدّث_إعداد` | `pylsp.workspace.Document.update_config` | دالة |
| `بيلسب_وركسباك_دوكومينت_سيس_مسار` | `pylsp.workspace.Document.sys_path` | دالة |
| `بيلسب_وركسباك_دوكومينت_كلمة_عند_بوسيتيون` | `pylsp.workspace.Document.word_at_position` | دالة |
| `بيلسب_وركسباك_دوكومينت_وفسيت_عند_بوسيتيون` | `pylsp.workspace.Document.offset_at_position` | دالة |
| `بيلسب_وركسباك_سيل` | `pylsp.workspace.Cell` | دالة |
| `بيلسب_وركسباك_قفل` | `pylsp.workspace.lock` | دالة |
| `بيلسب_وركسباك_نوتيبوك` | `pylsp.workspace.Notebook` | دالة |
| `بيلسب_وركسباك_نوتيبوك_أضف_سيلس` | `pylsp.workspace.Notebook.add_cells` | دالة |
| `بيلسب_وركسباك_نوتيبوك_احذف_سيلس` | `pylsp.workspace.Notebook.remove_cells` | دالة |
| `بيلسب_وركسباك_نوتيبوك_جيدي_ناميس` | `pylsp.workspace.Notebook.jedi_names` | دالة |
| `بيلسب_وركسباك_نوتيبوك_سيل_بيانات` | `pylsp.workspace.Notebook.cell_data` | دالة |
| `بيلسب_وركسباك_وركسباك` | `pylsp.workspace.Workspace` | دالة |
| `بيلسب_وركسباك_وركسباك_أضف_نوتيبوك_سيلس` | `pylsp.workspace.Workspace.add_notebook_cells` | دالة |
| `بيلسب_وركسباك_وركسباك_أغلق` | `pylsp.workspace.Workspace.close` | دالة |
| `بيلسب_وركسباك_وركسباك_ابلي_يديت` | `pylsp.workspace.Workspace.apply_edit` | دالة |
| `بيلسب_وركسباك_وركسباك_احذف_نوتيبوك_سيلس` | `pylsp.workspace.Workspace.remove_notebook_cells` | دالة |
| `بيلسب_وركسباك_وركسباك_بوبليش_دياجنوستيكس` | `pylsp.workspace.Workspace.publish_diagnostics` | دالة |
| `بيلسب_وركسباك_وركسباك_بوت_دوكومينت` | `pylsp.workspace.Workspace.put_document` | دالة |
| `بيلسب_وركسباك_وركسباك_بوت_سيل_دوكومينت` | `pylsp.workspace.Workspace.put_cell_document` | دالة |
| `بيلسب_وركسباك_وركسباك_بوت_نوتيبوك_دوكومينت` | `pylsp.workspace.Workspace.put_notebook_document` | دالة |
| `بيلسب_وركسباك_وركسباك_تيمب_دوكومينت` | `pylsp.workspace.Workspace.temp_document` | دالة |
| `بيلسب_وركسباك_وركسباك_جلب_دوكومينت` | `pylsp.workspace.Workspace.get_document` | دالة |
| `بيلسب_وركسباك_وركسباك_جلب_سيل_دوكومينت` | `pylsp.workspace.Workspace.get_cell_document` | دالة |
| `بيلسب_وركسباك_وركسباك_جلب_ميب_دوكومينت` | `pylsp.workspace.Workspace.get_maybe_document` | دالة |
| `بيلسب_وركسباك_وركسباك_حدّث_إعداد` | `pylsp.workspace.Workspace.update_config` | دالة |
| `بيلسب_وركسباك_وركسباك_حدّث_دوكومينت` | `pylsp.workspace.Workspace.update_document` | دالة |
| `بيلسب_وركسباك_وركسباك_حدّث_نوتيبوك_ميتاداتا` | `pylsp.workspace.Workspace.update_notebook_metadata` | دالة |
| `بيلسب_وركسباك_وركسباك_رم_دوكومينت` | `pylsp.workspace.Workspace.rm_document` | دالة |
| `بيلسب_وركسباك_وركسباك_ريبورت_بروجريس` | `pylsp.workspace.Workspace.report_progress` | دالة |
| `بيلسب_وركسباك_وركسباك_ساورك_روتس` | `pylsp.workspace.Workspace.source_roots` | دالة |
| `بيلسب_وركسباك_وركسباك_سجل_ميساج` | `pylsp.workspace.Workspace.log_message` | دالة |
| `بيلسب_وركسباك_وركسباك_شو_ميساج` | `pylsp.workspace.Workspace.show_message` | دالة |
| `بيلسب_وركسباك_وركسباك_هل_لوكال` | `pylsp.workspace.Workspace.is_local` | دالة |
| `بيلسب_وريس_إلى_فس_مسار` | `pylsp.uris.to_fs_path` | دالة |
| `بيلسب_وريس_فروم_فس_مسار` | `pylsp.uris.from_fs_path` | دالة |
| `بيلسب_وريس_ورلبارس` | `pylsp.uris.urlparse` | دالة |
| `بيلسب_وريس_ورلونبارس` | `pylsp.uris.urlunparse` | دالة |
| `بيلسب_وريس_وري_ويث` | `pylsp.uris.uri_with` | دالة |
| `بيلسب_IS_WIN` | `pylsp.IS_WIN` | ثابت |
| `بيلسب_PYLSP` | `pylsp.PYLSP` | ثابت |
| `بيلسب_إعداد_إعداد_PYLSP` | `pylsp.config.config.PYLSP` | ثابت |
| `بيلسب_إعداد_بيكوديستيل_كونف_إعداد_KEY` | `pylsp.config.pycodestyle_conf.CONFIG_KEY` | ثابت |
| `بيلسب_إعداد_فلاك_8_كونف_إعداد_KEY` | `pylsp.config.flake8_conf.CONFIG_KEY` | ثابت |
| `بيلسب_بلوجينس_بيلينت_لينت_PIPE` | `pylsp.plugins.pylint_lint.PIPE` | ثابت |
| `بيلسب_بلوجينس_ديفينيتيون_MAX_JEDI_GOTO_HOPS` | `pylsp.plugins.definition.MAX_JEDI_GOTO_HOPS` | ثابت |
| `بيلسب_بلوجينس_ديفينيتيون_TYPE_تشيكينج` | `pylsp.plugins.definition.TYPE_CHECKING` | ثابت |
| `بيلسب_بلوجينس_روب_اوتويمبورت_MAX_ريسولتس_CODE_اكتيونس` | `pylsp.plugins.rope_autoimport.MAX_RESULTS_CODE_ACTIONS` | ثابت |
| `بيلسب_بلوجينس_روب_اوتويمبورت_MAX_ريسولتس_كومبليتيونس` | `pylsp.plugins.rope_autoimport.MAX_RESULTS_COMPLETIONS` | ثابت |
| `بيلسب_بلوجينس_فلاك_8_لينت_PIPE` | `pylsp.plugins.flake8_lint.PIPE` | ثابت |
| `بيلسب_بلوجينس_فلاك_8_لينت_إنشاء_NO_نافذة` | `pylsp.plugins.flake8_lint.CREATE_NO_WINDOW` | ثابت |
| `بيلسب_بلوجينس_مكاب_لينت_افتراضي_ثريشولد` | `pylsp.plugins.mccabe_lint.DEFAULT_THRESHOLD` | ثابت |
| `بيلسب_بلوجينس_مكاب_لينت_ثريشولد` | `pylsp.plugins.mccabe_lint.THRESHOLD` | ثابت |
| `بيلسب_بيثون_لسب_LINT_ديباونك_S` | `pylsp.python_lsp.LINT_DEBOUNCE_S` | ثابت |
| `بيلسب_بيثون_لسب_MAX_وركيرس` | `pylsp.python_lsp.MAX_WORKERS` | ثابت |
| `بيلسب_بيثون_لسب_بارينت_بروسيس_WATCH_ينتيرفال` | `pylsp.python_lsp.PARENT_PROCESS_WATCH_INTERVAL` | ثابت |
| `بيلسب_لسب_نص_دوكومينت_تزامن_كيند_FULL` | `pylsp.lsp.TextDocumentSyncKind.FULL` | ثابت |
| `بيلسب_لسب_نص_دوكومينت_تزامن_كيند_NONE` | `pylsp.lsp.TextDocumentSyncKind.NONE` | ثابت |
| `بيلسب_لسب_نص_دوكومينت_تزامن_كيند_ينكريمينتال` | `pylsp.lsp.TextDocumentSyncKind.INCREMENTAL` | ثابت |
| `بيلسب_وركسباك_وركسباك_M_APPLY_EDIT` | `pylsp.workspace.Workspace.M_APPLY_EDIT` | ثابت |
| `بيلسب_وركسباك_وركسباك_M_LOG_ميساج` | `pylsp.workspace.Workspace.M_LOG_MESSAGE` | ثابت |
| `بيلسب_وركسباك_وركسباك_M_SHOW_ميساج` | `pylsp.workspace.Workspace.M_SHOW_MESSAGE` | ثابت |
| `بيلسب_وركسباك_وركسباك_M_بروجريس` | `pylsp.workspace.Workspace.M_PROGRESS` | ثابت |
| `بيلسب_وركسباك_وركسباك_M_بوبليش_دياجنوستيكس` | `pylsp.workspace.Workspace.M_PUBLISH_DIAGNOSTICS` | ثابت |
| `بيلسب_وركسباك_وركسباك_M_ينيتياليز_بروجريس` | `pylsp.workspace.Workspace.M_INITIALIZE_PROGRESS` | ثابت |
| `بيلسب_وريس_IS_WIN` | `pylsp.uris.IS_WIN` | ثابت |
