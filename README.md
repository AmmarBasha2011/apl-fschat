Last updated: 2026-12-06

# مكتبة fschat للغة APL

مكتبة fastchat للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `fastchat`.

## التثبيت

```
عمار مكتبة تحميل fschat
```

أو من داخل مشروعك:

```apl
استورد fastchat
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `fastchat`، فلازم تكون متسطبة:

```
pip install fschat
```

## الكلمات اللي بتضيفها

**249 عنصراً عربياً** (الدوال: 186، الثوابت: 63).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فاستشات_بيانات_جلب_إحصاءات_توكينيز_داتاسيت` | `fastchat.data.get_stats.tokenize_dataset` | دالة |
| `فاستشات_بيانات_جلب_إحصاءات_توكينيز_واحد_عينة` | `fastchat.data.get_stats.tokenize_one_sample` | دالة |
| `فاستشات_بيانات_جلب_إحصاءات_كومبوت_إحصاءات` | `fastchat.data.get_stats.compute_stats` | دالة |
| `فاستشات_بيانات_صفّي_ورونج_فورمات_شاولد_سكيب` | `fastchat.data.filter_wrong_format.should_skip` | دالة |
| `فاستشات_بيانات_قسّم_لونج_كونفيرساتيون_صفّي_ينفاليد_روليس` | `fastchat.data.split_long_conversation.filter_invalid_roles` | دالة |
| `فاستشات_بيانات_قسّم_لونج_كونفيرساتيون_قسّم_كل` | `fastchat.data.split_long_conversation.split_all` | دالة |
| `فاستشات_بيانات_قسّم_لونج_كونفيرساتيون_قسّم_واحد_عينة` | `fastchat.data.split_long_conversation.split_one_sample` | دالة |
| `فاستشات_بيانات_قسّم_لونج_كونفيرساتيون_ماك_عينة` | `fastchat.data.split_long_conversation.make_sample` | دالة |
| `فاستشات_بيانات_قسّم_لونج_كونفيرساتيون_مين` | `fastchat.data.split_long_conversation.main` | دالة |
| `فاستشات_بيانات_قسّم_لونج_كونفيرساتيون_وركير` | `fastchat.data.split_long_conversation.worker` | دالة |
| `فاستشات_بيانات_كلين_شاريجبت_ريفورمات_كود` | `fastchat.data.clean_sharegpt.reformat_code` | دالة |
| `فاستشات_بيانات_كلين_شاريجبت_كلين_هتمل_كل` | `fastchat.data.clean_sharegpt.clean_html_all` | دالة |
| `فاستشات_بيانات_كلين_شاريجبت_كلين_هتمل_واحد_عينة` | `fastchat.data.clean_sharegpt.clean_html_one_sample` | دالة |
| `فاستشات_بيانات_كلين_شاريجبت_مين` | `fastchat.data.clean_sharegpt.main` | دالة |
| `فاستشات_بيانات_كلين_شاريجبت_هتمل_إلى_ماركدون` | `fastchat.data.clean_sharegpt.html_to_markdown` | دالة |
| `فاستشات_بيانات_كلين_شاريجبت_يحتوي_بلوكيد_كلمات` | `fastchat.data.clean_sharegpt.contain_blocked_words` | دالة |
| `فاستشات_بيانات_هاردكوديد_كويستيونس_يدينتيتي_كويستيونس` | `fastchat.data.hardcoded_questions.identity_questions` | دالة |
| `فاستشات_بيانات_وبتيونال_ريبلاك_ريبلاك` | `fastchat.data.optional_replace.replace` | دالة |
| `فاستشات_بيانات_وبتيونال_ريبلاك_ريبلاك_سبيسيال_توكينس` | `fastchat.data.optional_replace.replace_special_tokens` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير` | `fastchat.serve.base_model_worker.BaseModelWorker` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_جلب_ستاتوس` | `fastchat.serve.base_model_worker.BaseModelWorker.get_status` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_جلب_كونف_تيمبلات` | `fastchat.serve.base_model_worker.BaseModelWorker.get_conv_template` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_جلب_كويوي_طول` | `fastchat.serve.base_model_worker.BaseModelWorker.get_queue_length` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_جلب_يمبيدينجس` | `fastchat.serve.base_model_worker.BaseModelWorker.get_embeddings` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_جينيرات_تدفق_جات` | `fastchat.serve.base_model_worker.BaseModelWorker.generate_stream_gate` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_جينيرات_جات` | `fastchat.serve.base_model_worker.BaseModelWorker.generate_gate` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_ريجيستير_إلى_كونترولير` | `fastchat.serve.base_model_worker.BaseModelWorker.register_to_controller` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_سيند_هيرت_بيت` | `fastchat.serve.base_model_worker.BaseModelWorker.send_heart_beat` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_عدد_توكين` | `fastchat.serve.base_model_worker.BaseModelWorker.count_token` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_ماك_كونف_تيمبلات` | `fastchat.serve.base_model_worker.BaseModelWorker.make_conv_template` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_أساس_موديل_وركير_ينيت_هيرت_بيت` | `fastchat.serve.base_model_worker.BaseModelWorker.init_heart_beat` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_إنشاء_باكجراوند_تاسكس` | `fastchat.serve.base_model_worker.create_background_tasks` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_ابي_جلب_ستاتوس` | `fastchat.serve.base_model_worker.api_get_status` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_ابي_جلب_كونف` | `fastchat.serve.base_model_worker.api_get_conv` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_ابي_جلب_يمبيدينجس` | `fastchat.serve.base_model_worker.api_get_embeddings` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_ابي_جينيرات` | `fastchat.serve.base_model_worker.api_generate` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_ابي_جينيرات_تدفق` | `fastchat.serve.base_model_worker.api_generate_stream` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_ابي_عدد_توكين` | `fastchat.serve.base_model_worker.api_count_token` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_ابي_موديل_ديتيلس` | `fastchat.serve.base_model_worker.api_model_details` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_اكوير_وركير_سيمافور` | `fastchat.serve.base_model_worker.acquire_worker_semaphore` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_ريليس_وركير_سيمافور` | `fastchat.serve.base_model_worker.release_worker_semaphore` | دالة |
| `فاستشات_سيرف_أساس_موديل_وركير_هيرت_بيت_وركير` | `fastchat.serve.base_model_worker.heart_beat_worker` | دالة |
| `فاستشات_سيرف_ابي_بروفيدير_انثروبيك_ابي_تدفق_تكرار` | `fastchat.serve.api_provider.anthropic_api_stream_iter` | دالة |
| `فاستشات_سيرف_ابي_بروفيدير_بارد_ابي_تدفق_تكرار` | `fastchat.serve.api_provider.bard_api_stream_iter` | دالة |
| `فاستشات_سيرف_ابي_بروفيدير_جلب_ابي_بروفيدير_تدفق_تكرار` | `fastchat.serve.api_provider.get_api_provider_stream_iter` | دالة |
| `فاستشات_سيرف_ابي_بروفيدير_جيميني_ابي_تدفق_تكرار` | `fastchat.serve.api_provider.gemini_api_stream_iter` | دالة |
| `فاستشات_سيرف_ابي_بروفيدير_ميسترال_ابي_تدفق_تكرار` | `fastchat.serve.api_provider.mistral_api_stream_iter` | دالة |
| `فاستشات_سيرف_ابي_بروفيدير_نفيديا_ابي_تدفق_تكرار` | `fastchat.serve.api_provider.nvidia_api_stream_iter` | دالة |
| `فاستشات_سيرف_ابي_بروفيدير_وبيني_ابي_تدفق_تكرار` | `fastchat.serve.api_provider.openai_api_stream_iter` | دالة |
| `فاستشات_سيرف_ابي_بروفيدير_ي_2_ابي_تدفق_تكرار` | `fastchat.serve.api_provider.ai2_api_stream_iter` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_اب_ستارتوب` | `fastchat.serve.call_monitor.app_startup` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_جلب_موديل_استدعاء_إحصاءات` | `fastchat.serve.call_monitor.get_model_call_stats` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_جلب_موديل_استدعاء_حد` | `fastchat.serve.call_monitor.get_model_call_limit` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_جلب_نوم_وسيرس` | `fastchat.serve.call_monitor.get_num_users` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_جلب_نوم_وسيرس_يوم` | `fastchat.serve.call_monitor.get_num_users_day` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_جلب_وسير_استدعاء_إحصاءات` | `fastchat.serve.call_monitor.get_user_call_stats` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_حدّث_موديل_استدعاء_حد` | `fastchat.serve.call_monitor.update_model_call_limit` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_مونيتور` | `fastchat.serve.call_monitor.Monitor` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_مونيتور_جلب_موديل_استدعاء_إحصاءات` | `fastchat.serve.call_monitor.Monitor.get_model_call_stats` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_مونيتور_جلب_موديل_استدعاء_حد` | `fastchat.serve.call_monitor.Monitor.get_model_call_limit` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_مونيتور_جلب_نوم_وسيرس` | `fastchat.serve.call_monitor.Monitor.get_num_users` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_مونيتور_جلب_وسير_استدعاء_إحصاءات` | `fastchat.serve.call_monitor.Monitor.get_user_call_stats` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_مونيتور_حدّث_إحصاءات` | `fastchat.serve.call_monitor.Monitor.update_stats` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_مونيتور_حدّث_موديل_استدعاء_حد` | `fastchat.serve.call_monitor.Monitor.update_model_call_limit` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_مونيتور_هل_موديل_حد_ريتشيد` | `fastchat.serve.call_monitor.Monitor.is_model_limit_reached` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_مونيتور_هل_وسير_حد_ريتشيد` | `fastchat.serve.call_monitor.Monitor.is_user_limit_reached` | دالة |
| `فاستشات_سيرف_استدعاء_مونيتور_هل_حد_ريتشيد` | `fastchat.serve.call_monitor.is_limit_reached` | دالة |
| `فاستشات_سيرف_تيست_ثراوغبوت_مين` | `fastchat.serve.test_throughput.main` | دالة |
| `فاستشات_سيرف_كونترولير_إنشاء_كونترولير` | `fastchat.serve.controller.create_controller` | دالة |
| `فاستشات_سيرف_كونترولير_جلب_وركير_ادريس` | `fastchat.serve.controller.get_worker_address` | دالة |
| `فاستشات_سيرف_كونترولير_ديسباتش_ميثود` | `fastchat.serve.controller.DispatchMethod` | دالة |
| `فاستشات_سيرف_كونترولير_ديسباتش_ميثود_فروم_نص` | `fastchat.serve.controller.DispatchMethod.from_str` | دالة |
| `فاستشات_سيرف_كونترولير_ريجيستير_وركير` | `fastchat.serve.controller.register_worker` | دالة |
| `فاستشات_سيرف_كونترولير_ريسيف_هيرت_بيت` | `fastchat.serve.controller.receive_heart_beat` | دالة |
| `فاستشات_سيرف_كونترولير_ريفريش_كل_وركيرس` | `fastchat.serve.controller.refresh_all_workers` | دالة |
| `فاستشات_سيرف_كونترولير_قائمة_لانجواج_موديلس` | `fastchat.serve.controller.list_language_models` | دالة |
| `فاستشات_سيرف_كونترولير_قائمة_موديلس` | `fastchat.serve.controller.list_models` | دالة |
| `فاستشات_سيرف_كونترولير_قائمة_مولتيمودال_موديلس` | `fastchat.serve.controller.list_multimodal_models` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير` | `fastchat.serve.controller.Controller` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_احذف_ستال_وركيرس_حسب_يكسبيراتيون` | `fastchat.serve.controller.Controller.remove_stale_workers_by_expiration` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_احذف_وركير` | `fastchat.serve.controller.Controller.remove_worker` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_جلب_وركير_ادريس` | `fastchat.serve.controller.Controller.get_worker_address` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_جلب_وركير_ستاتوس` | `fastchat.serve.controller.Controller.get_worker_status` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_ريجيستير_وركير` | `fastchat.serve.controller.Controller.register_worker` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_ريسيف_هيرت_بيت` | `fastchat.serve.controller.Controller.receive_heart_beat` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_ريفريش_كل_وركيرس` | `fastchat.serve.controller.Controller.refresh_all_workers` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_قائمة_لانجواج_موديلس` | `fastchat.serve.controller.Controller.list_language_models` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_قائمة_موديلس` | `fastchat.serve.controller.Controller.list_models` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_قائمة_مولتيمودال_موديلس` | `fastchat.serve.controller.Controller.list_multimodal_models` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_هاندل_نو_وركير` | `fastchat.serve.controller.Controller.handle_no_worker` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_هاندل_وركير_مهلة` | `fastchat.serve.controller.Controller.handle_worker_timeout` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_وركير_ابي_جلب_ستاتوس` | `fastchat.serve.controller.Controller.worker_api_get_status` | دالة |
| `فاستشات_سيرف_كونترولير_كونترولير_وركير_ابي_جينيرات_تدفق` | `fastchat.serve.controller.Controller.worker_api_generate_stream` | دالة |
| `فاستشات_سيرف_كونترولير_هيرت_بيت_كونترولير` | `fastchat.serve.controller.heart_beat_controller` | دالة |
| `فاستشات_سيرف_كونترولير_وركير_ابي_جلب_ستاتوس` | `fastchat.serve.controller.worker_api_get_status` | دالة |
| `فاستشات_سيرف_كونترولير_وركير_ابي_جينيرات_تدفق` | `fastchat.serve.controller.worker_api_generate_stream` | دالة |
| `فاستشات_سيرف_كونترولير_وركير_معلومات` | `fastchat.serve.controller.WorkerInfo` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_إنشاء_باكجراوند_تاسكس` | `fastchat.serve.huggingface_api_worker.create_background_tasks` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_إنشاء_هوجينجفاك_ابي_وركير` | `fastchat.serve.huggingface_api_worker.create_huggingface_api_worker` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_ابي_جلب_ستاتوس` | `fastchat.serve.huggingface_api_worker.api_get_status` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_ابي_جلب_كونف` | `fastchat.serve.huggingface_api_worker.api_get_conv` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_ابي_جلب_يمبيدينجس` | `fastchat.serve.huggingface_api_worker.api_get_embeddings` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_ابي_جينيرات` | `fastchat.serve.huggingface_api_worker.api_generate` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_ابي_جينيرات_تدفق` | `fastchat.serve.huggingface_api_worker.api_generate_stream` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_ابي_عدد_توكين` | `fastchat.serve.huggingface_api_worker.api_count_token` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_ابي_موديل_ديتيلس` | `fastchat.serve.huggingface_api_worker.api_model_details` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_اكوير_وركير_سيمافور` | `fastchat.serve.huggingface_api_worker.acquire_worker_semaphore` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_جلب_جين_كوارجس` | `fastchat.serve.huggingface_api_worker.get_gen_kwargs` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_ريليس_وركير_سيمافور` | `fastchat.serve.huggingface_api_worker.release_worker_semaphore` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_كاولد_بي_إيقاف` | `fastchat.serve.huggingface_api_worker.could_be_stop` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_هوجينجفاك_ابي_وركير` | `fastchat.serve.huggingface_api_worker.HuggingfaceApiWorker` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_هوجينجفاك_ابي_وركير_جلب_يمبيدينجس` | `fastchat.serve.huggingface_api_worker.HuggingfaceApiWorker.get_embeddings` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_هوجينجفاك_ابي_وركير_جينيرات_تدفق_جات` | `fastchat.serve.huggingface_api_worker.HuggingfaceApiWorker.generate_stream_gate` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_هوجينجفاك_ابي_وركير_جينيرات_جات` | `fastchat.serve.huggingface_api_worker.HuggingfaceApiWorker.generate_gate` | دالة |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_هوجينجفاك_ابي_وركير_عدد_توكين` | `fastchat.serve.huggingface_api_worker.HuggingfaceApiWorker.count_token` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_إنشاء_تشات_كومبليتيون` | `fastchat.serve.openai_api_server.create_chat_completion` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_إنشاء_خطأ_ريسبونس` | `fastchat.serve.openai_api_server.create_error_response` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_إنشاء_كومبليتيون` | `fastchat.serve.openai_api_server.create_completion` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_إنشاء_وبيني_ابي_سيرفير` | `fastchat.serve.openai_api_server.create_openai_api_server` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_إنشاء_وبيني_لوجبروبس` | `fastchat.serve.openai_api_server.create_openai_logprobs` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_إنشاء_يمبيدينجس` | `fastchat.serve.openai_api_server.create_embeddings` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_اب_سيتينجس` | `fastchat.serve.openai_api_server.AppSettings` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_بروسيس_ينبوت` | `fastchat.serve.openai_api_server.process_input` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_تشات_كومبليتيون_تدفق_جينيراتور` | `fastchat.serve.openai_api_server.chat_completion_stream_generator` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_تشيك_ابي_مفتاح` | `fastchat.serve.openai_api_server.check_api_key` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_تشيك_ريكويستس` | `fastchat.serve.openai_api_server.check_requests` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_تشيك_طول` | `fastchat.serve.openai_api_server.check_length` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_تشيك_موديل` | `fastchat.serve.openai_api_server.check_model` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_جلب_جين_بارامس` | `fastchat.serve.openai_api_server.get_gen_params` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_جلب_كونف` | `fastchat.serve.openai_api_server.get_conv` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_جلب_وركير_ادريس` | `fastchat.serve.openai_api_server.get_worker_address` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_جلب_يمبيدينج` | `fastchat.serve.openai_api_server.get_embedding` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_جينيرات_كومبليتيون` | `fastchat.serve.openai_api_server.generate_completion` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_جينيرات_كومبليتيون_تدفق` | `fastchat.serve.openai_api_server.generate_completion_stream` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_جينيرات_كومبليتيون_تدفق_جينيراتور` | `fastchat.serve.openai_api_server.generate_completion_stream_generator` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_شو_افيلابل_موديلس` | `fastchat.serve.openai_api_server.show_available_models` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_عدد_توكينس` | `fastchat.serve.openai_api_server.count_tokens` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_فاليداتيون_استثناء_هاندلير` | `fastchat.serve.openai_api_server.validation_exception_handler` | دالة |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_فيتش_ريموت` | `fastchat.serve.openai_api_server.fetch_remote` | دالة |
| `فاستشات_كونستانتس_خطأ_كود` | `fastchat.constants.ErrorCode` | دالة |
| `فاستشات_كونفيرساتيون_جلب_كونف_تيمبلات` | `fastchat.conversation.get_conv_template` | دالة |
| `فاستشات_كونفيرساتيون_ريجيستير_كونف_تيمبلات` | `fastchat.conversation.register_conv_template` | دالة |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل` | `fastchat.conversation.SeparatorStyle` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون` | `fastchat.conversation.Conversation` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_ألحق_ميساج` | `fastchat.conversation.Conversation.append_message` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_إلى_جراديو_تشاتبوت` | `fastchat.conversation.Conversation.to_gradio_chatbot` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_إلى_وبيني_ابي_ميساجيس` | `fastchat.conversation.Conversation.to_openai_api_messages` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_انسخ` | `fastchat.conversation.Conversation.copy` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_جلب_برومبت` | `fastchat.conversation.Conversation.get_prompt` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_جلب_يماجيس` | `fastchat.conversation.Conversation.get_images` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_حدّث_آخر_ميساج` | `fastchat.conversation.Conversation.update_last_message` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_ضبط_سيستيم_ميساج` | `fastchat.conversation.Conversation.set_system_message` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_قاموس` | `fastchat.conversation.Conversation.dict` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_كونفيرت_يماج_إلى_أساس_64` | `fastchat.conversation.Conversation.convert_image_to_base64` | دالة |
| `فاستشات_كونفيرساتيون_كونفيرساتيون_يكستراكت_نص_فروم_ميساجيس` | `fastchat.conversation.Conversation.extract_text_from_messages` | دالة |
| `فاستشات_مودوليس_اوق_AWQ_إعداد` | `fastchat.modules.awq.AWQConfig` | دالة |
| `فاستشات_مودوليس_اوق_جد_اوق_كبت` | `fastchat.modules.awq.find_awq_ckpt` | دالة |
| `فاستشات_مودوليس_اوق_حمّل_اوق_كوانتيزيد` | `fastchat.modules.awq.load_awq_quantized` | دالة |
| `فاستشات_مودوليس_جبتق_جبتق_إعداد` | `fastchat.modules.gptq.GptqConfig` | دالة |
| `فاستشات_مودوليس_جبتق_جد_جبتق_كبت` | `fastchat.modules.gptq.find_gptq_ckpt` | دالة |
| `فاستشات_مودوليس_جبتق_حمّل_جبتق_كوانتيزيد` | `fastchat.modules.gptq.load_gptq_quantized` | دالة |
| `فاستشات_مودوليس_كسفاستيرترانسفورمير_حمّل_كسفت_موديل` | `fastchat.modules.xfastertransformer.load_xft_model` | دالة |
| `فاستشات_مودوليس_كسفاستيرترانسفورمير_كسفت_إعداد` | `fastchat.modules.xfastertransformer.XftConfig` | دالة |
| `فاستشات_مودوليس_كسفاستيرترانسفورمير_كسفت_موديل` | `fastchat.modules.xfastertransformer.XftModel` | دالة |
| `فاستشات_مودوليس_يكسلاما_حمّل_يكسلاما_موديل` | `fastchat.modules.exllama.load_exllama_model` | دالة |
| `فاستشات_مودوليس_يكسلاما_يكسلاما_إعداد` | `fastchat.modules.exllama.ExllamaConfig` | دالة |
| `فاستشات_مودوليس_يكسلاما_يكسلاما_موديل` | `fastchat.modules.exllama.ExllamaModel` | دالة |
| `فاستشات_وتيلس_بارس_جراديو_اوث_كريدس` | `fastchat.utils.parse_gradio_auth_creds` | دالة |
| `فاستشات_وتيلس_بريتي_برينت_سيمافور` | `fastchat.utils.pretty_print_semaphore` | دالة |
| `فاستشات_وتيلس_بويلد_لوجير` | `fastchat.utils.build_logger` | دالة |
| `فاستشات_وتيلس_تدفق_إلى_لوجير` | `fastchat.utils.StreamToLogger` | دالة |
| `فاستشات_وتيلس_تدفق_إلى_لوجير_اكتب` | `fastchat.utils.StreamToLogger.write` | دالة |
| `فاستشات_وتيلس_تدفق_إلى_لوجير_فلوش` | `fastchat.utils.StreamToLogger.flush` | دالة |
| `فاستشات_وتيلس_تكرار_وفير_اسينك` | `fastchat.utils.iter_over_async` | دالة |
| `فاستشات_وتيلس_جلب_جبو_ميموري` | `fastchat.utils.get_gpu_memory` | دالة |
| `فاستشات_وتيلس_جلب_كونتيكست_طول` | `fastchat.utils.get_context_length` | دالة |
| `فاستشات_وتيلس_حمّل_يماج` | `fastchat.utils.load_image` | دالة |
| `فاستشات_وتيلس_ديتيكت_لانجواج` | `fastchat.utils.detect_language` | دالة |
| `فاستشات_وتيلس_ديسابل_تورتش_ينيت` | `fastchat.utils.disable_torch_init` | دالة |
| `فاستشات_وتيلس_شغّل_كمد` | `fastchat.utils.run_cmd` | دالة |
| `فاستشات_وتيلس_كلين_فلانت_5_كبت` | `fastchat.utils.clean_flant5_ckpt` | دالة |
| `فاستشات_وتيلس_موديراتيون_صفّي` | `fastchat.utils.moderation_filter` | دالة |
| `فاستشات_وتيلس_نص_إلى_تورتش_دتيب` | `fastchat.utils.str_to_torch_dtype` | دالة |
| `فاستشات_وتيلس_هل_بارتيال_إيقاف` | `fastchat.utils.is_partial_stop` | دالة |
| `فاستشات_وتيلس_هل_سينتينك_كومبليت` | `fastchat.utils.is_sentence_complete` | دالة |
| `فاستشات_وتيلس_وي_موديراتيون` | `fastchat.utils.oai_moderation` | دالة |
| `فاستشات_بيانات_جلب_إحصاءات_K` | `fastchat.data.get_stats.K` | ثابت |
| `فاستشات_بيانات_جلب_إحصاءات_M` | `fastchat.data.get_stats.M` | ثابت |
| `فاستشات_سيرف_أساس_موديل_وركير_وركير_HEART_BEAT_ينتيرفال` | `fastchat.serve.base_model_worker.WORKER_HEART_BEAT_INTERVAL` | ثابت |
| `فاستشات_سيرف_استدعاء_مونيتور_LOG_DIR` | `fastchat.serve.call_monitor.LOG_DIR` | ثابت |
| `فاستشات_سيرف_استدعاء_مونيتور_ريفريش_ينتيرفال_SEC` | `fastchat.serve.call_monitor.REFRESH_INTERVAL_SEC` | ثابت |
| `فاستشات_سيرف_كونترولير_سيرفير_ERROR_MSG` | `fastchat.serve.controller.SERVER_ERROR_MSG` | ثابت |
| `فاستشات_سيرف_كونترولير_كونترولير_HEART_BEAT_يكسبيراتيون` | `fastchat.serve.controller.CONTROLLER_HEART_BEAT_EXPIRATION` | ثابت |
| `فاستشات_سيرف_كونترولير_وركير_API_مهلة` | `fastchat.serve.controller.WORKER_API_TIMEOUT` | ثابت |
| `فاستشات_سيرف_هوجينجفاك_ابي_وركير_سيرفير_ERROR_MSG` | `fastchat.serve.huggingface_api_worker.SERVER_ERROR_MSG` | ثابت |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_وركير_API_مهلة` | `fastchat.serve.openai_api_server.WORKER_API_TIMEOUT` | ثابت |
| `فاستشات_سيرف_وبيني_ابي_سيرفير_وركير_API_يمبيدينج_BATCH_SIZE` | `fastchat.serve.openai_api_server.WORKER_API_EMBEDDING_BATCH_SIZE` | ثابت |
| `فاستشات_كونستانتس_INPUT_CHAR_LEN_LIMIT` | `fastchat.constants.INPUT_CHAR_LEN_LIMIT` | ثابت |
| `فاستشات_كونستانتس_RATE_LIMIT_MSG` | `fastchat.constants.RATE_LIMIT_MSG` | ثابت |
| `فاستشات_كونستانتس_REPO_PATH` | `fastchat.constants.REPO_PATH` | ثابت |
| `فاستشات_كونستانتس_SLOW_MODEL_MSG` | `fastchat.constants.SLOW_MODEL_MSG` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_CUDA_OUT_OF_ميموري` | `fastchat.constants.ErrorCode.CUDA_OUT_OF_MEMORY` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_NO_بيرميسيون` | `fastchat.constants.ErrorCode.NO_PERMISSION` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_PARAM_OUT_OF_RANGE` | `fastchat.constants.ErrorCode.PARAM_OUT_OF_RANGE` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_QUOTA_يكسيديد` | `fastchat.constants.ErrorCode.QUOTA_EXCEEDED` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_RATE_LIMIT` | `fastchat.constants.ErrorCode.RATE_LIMIT` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_جراديو_تدفق_ونكنون_ERROR` | `fastchat.constants.ErrorCode.GRADIO_STREAM_UNKNOWN_ERROR` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_جراديو_ريكويست_ERROR` | `fastchat.constants.ErrorCode.GRADIO_REQUEST_ERROR` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_فاليداتيون_TYPE_ERROR` | `fastchat.constants.ErrorCode.VALIDATION_TYPE_ERROR` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_كونترولير_NO_وركير` | `fastchat.constants.ErrorCode.CONTROLLER_NO_WORKER` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_كونترولير_وركير_مهلة` | `fastchat.constants.ErrorCode.CONTROLLER_WORKER_TIMEOUT` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_كونتيكست_وفيرفلو` | `fastchat.constants.ErrorCode.CONTEXT_OVERFLOW` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_ينتيرنال_ERROR` | `fastchat.constants.ErrorCode.INTERNAL_ERROR` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_ينجين_وفيرلوديد` | `fastchat.constants.ErrorCode.ENGINE_OVERLOADED` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_ينفاليد_AUTH_KEY` | `fastchat.constants.ErrorCode.INVALID_AUTH_KEY` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_ينفاليد_MODEL` | `fastchat.constants.ErrorCode.INVALID_MODEL` | ثابت |
| `فاستشات_كونستانتس_خطأ_كود_ينكوريكت_AUTH_KEY` | `fastchat.constants.ErrorCode.INCORRECT_AUTH_KEY` | ثابت |
| `فاستشات_كونستانتس_سيرفير_ERROR_MSG` | `fastchat.constants.SERVER_ERROR_MSG` | ثابت |
| `فاستشات_كونستانتس_سيسيون_يكسبيراتيون_TIME` | `fastchat.constants.SESSION_EXPIRATION_TIME` | ثابت |
| `فاستشات_كونستانتس_كونترولير_HEART_BEAT_يكسبيراتيون` | `fastchat.constants.CONTROLLER_HEART_BEAT_EXPIRATION` | ثابت |
| `فاستشات_كونستانتس_كونفيرساتيون_LIMIT_MSG` | `fastchat.constants.CONVERSATION_LIMIT_MSG` | ثابت |
| `فاستشات_كونستانتس_كونفيرساتيون_TURN_LIMIT` | `fastchat.constants.CONVERSATION_TURN_LIMIT` | ثابت |
| `فاستشات_كونستانتس_لوجدير` | `fastchat.constants.LOGDIR` | ثابت |
| `فاستشات_كونستانتس_موديراتيون_MSG` | `fastchat.constants.MODERATION_MSG` | ثابت |
| `فاستشات_كونستانتس_وركير_API_مهلة` | `fastchat.constants.WORKER_API_TIMEOUT` | ثابت |
| `فاستشات_كونستانتس_وركير_API_يمبيدينج_BATCH_SIZE` | `fastchat.constants.WORKER_API_EMBEDDING_BATCH_SIZE` | ثابت |
| `فاستشات_كونستانتس_وركير_HEART_BEAT_ينتيرفال` | `fastchat.constants.WORKER_HEART_BEAT_INTERVAL` | ثابت |
| `فاستشات_كونستانتس_يناكتيف_MSG` | `fastchat.constants.INACTIVE_MSG` | ثابت |
| `فاستشات_كونفيرساتيون_IMAGE_بلاسيهولدير_STR` | `fastchat.conversation.IMAGE_PLACEHOLDER_STR` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_ADD_COLON_SPACE_سينجل` | `fastchat.conversation.SeparatorStyle.ADD_COLON_SPACE_SINGLE` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_ADD_COLON_TWO` | `fastchat.conversation.SeparatorStyle.ADD_COLON_TWO` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_ADD_COLON_سينجل` | `fastchat.conversation.SeparatorStyle.ADD_COLON_SINGLE` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_ADD_NEW_LINE_سينجل` | `fastchat.conversation.SeparatorStyle.ADD_NEW_LINE_SINGLE` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_DOLLY` | `fastchat.conversation.SeparatorStyle.DOLLY` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_NO_COLON_TWO` | `fastchat.conversation.SeparatorStyle.NO_COLON_TWO` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_NO_COLON_سينجل` | `fastchat.conversation.SeparatorStyle.NO_COLON_SINGLE` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_ROBIN` | `fastchat.conversation.SeparatorStyle.ROBIN` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_RWKV` | `fastchat.conversation.SeparatorStyle.RWKV` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_YUAN2` | `fastchat.conversation.SeparatorStyle.YUAN2` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_تشاتجلم` | `fastchat.conversation.SeparatorStyle.CHATGLM` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_تشاتجلم3` | `fastchat.conversation.SeparatorStyle.CHATGLM3` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_تشاتمل` | `fastchat.conversation.SeparatorStyle.CHATML` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_تشاتينتيرن` | `fastchat.conversation.SeparatorStyle.CHATINTERN` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_ديبسيك_CHAT` | `fastchat.conversation.SeparatorStyle.DEEPSEEK_CHAT` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_فالكون_CHAT` | `fastchat.conversation.SeparatorStyle.FALCON_CHAT` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_فوينيكس` | `fastchat.conversation.SeparatorStyle.PHOENIX` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_لاما2` | `fastchat.conversation.SeparatorStyle.LLAMA2` | ثابت |
| `فاستشات_كونفيرساتيون_سيباراتور_ستيل_ميتاماث` | `fastchat.conversation.SeparatorStyle.METAMATH` | ثابت |
| `فاستشات_وتيلس_لوجدير` | `fastchat.utils.LOGDIR` | ثابت |
