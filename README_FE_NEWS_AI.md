# FE News AI Newsroom

## 1. Tóm tắt
FE News là bản tin nội bộ gửi hằng ngày cho CBGV FE toàn quốc. Quy trình hiện tại gồm thu thập tin từ website các đơn vị, Facebook, email submit. Sau đó biên tập trên template DOCX gồm text, ảnh rồi gửi qua hòm mail FE News.

Mục tiêu của giải pháp là tự động hoá tối đa các bước thu thập, chuẩn hoá, biên tập, kiểm tin, lắp template, tạo bản nháp email, đặt lịch gửi. Người làm bản tin chỉ cần duyệt cuối, sửa nhỏ nếu cần.

## 2. Vấn đề cần giải quyết
- Thu thập tin mất thời gian, phụ thuộc thao tác thủ công.
- Lỗi chính tả cơ bản xuất hiện thường xuyên.
- Có rủi ro sai thông tin, chưa có cơ chế đối chiếu tự động với nguồn public.
- Lắp template DOCX thủ công, tốn công chèn ảnh, canh định dạng.
- Gửi mail thủ công, khó đảm bảo đúng giờ, khó kiểm soát trạng thái duyệt.

## 3. Hướng tiếp cận
### 3.1 Nguyên tắc
- Grounded by source: mọi nội dung bản tin phải bám nguồn đã thu thập.
- Fact locking: các trường nhạy cảm như ngày, giờ, địa điểm, số liệu chỉ được lấy từ nguồn.
- Cảnh báo bắt buộc: nếu nghi ngờ sai lệch, hệ thống gắn cờ, hiển thị bằng chứng để người duyệt kiểm nhanh.
- Audit trail: lưu lịch sử thay đổi, truy vết nguồn, truy vết ai chỉnh.

### 3.2 Single-model, multi-agent
Dùng một mô hình VLM duy nhất cho toàn bộ tác vụ AI, phân tách theo nhiều agent vai trò. Các agent đều gọi chung model, khác nhau ở prompt, schema output, quy tắc kiểm soát.

Model đề xuất: Qwen2.5-VL-7B-Instruct. Model hỗ trợ cả text task, image understanding, OCR, trả JSON tốt cho pipeline. 

## 4. Kiến trúc hệ thống
### 4.1 Các khối chính
1. Collector: lấy tin từ website, Facebook, email submit.
2. Normalizer: làm sạch HTML, chuẩn hoá tên đơn vị, chuẩn hoá thời gian, chuẩn hoá ảnh.
3. Dedupe: lọc trùng cứng theo URL, ID post, lọc trùng mềm theo similarity.
4. Classifier: phân loại theo chuyên mục, gán tag, chấm điểm ưu tiên.
5. Writer: viết lại theo format FE News, sửa chính tả, giữ nguyên fact đã khoá.
6. Fact-checker: trích facts từ nguồn, so khớp với draft, tạo warnings kèm evidence.
7. Image agent: chọn ảnh phù hợp, OCR poster, tạo caption, alt-text, cảnh báo chất lượng.
8. Renderer: đổ dữ liệu vào template DOCX, chèn ảnh đúng quy chuẩn.
9. Approval, Scheduler: dashboard duyệt, tạo draft email, gửi theo lịch có điều kiện.

### 4.2 Luồng xử lý hằng ngày
1. Trigger theo lịch, ví dụ 06:30 mỗi ngày.
2. Collector chạy song song theo nguồn, lưu raw items vào DB.
3. Normalizer làm sạch, chuẩn hoá trường dữ liệu, chuẩn hoá ảnh.
4. Dedupe gộp tin trùng, hợp nhất danh sách nguồn.
5. Classifier gán chuyên mục, xếp ưu tiên, đề xuất thứ tự.
6. Writer tạo draft theo format FE News.
7. Fact-checker đối chiếu nguồn, tạo warnings, highlight chỗ lệch.
8. Image agent chọn ảnh, tạo caption, alt-text, OCR nếu cần.
9. Renderer tạo DOCX theo template, xuất file cuối.
10. Dashboard hiển thị bản preview, người biên tập duyệt.
11. Khi Approved, Scheduler tạo draft email, đặt lịch gửi tự động.

## 5. Định nghĩa agent, input, output
Tất cả agent trả JSON theo schema, không trả văn bản tự do.

### 5.1 Collector agent
Input: danh sách nguồn, khoảng thời gian.
Output: raw_item
- source_type: website, facebook, email
- source_url
- source_title
- published_at
- raw_html_or_text
- images: list URL, attachments

### 5.2 Normalizer agent
Input: raw_item
Output: clean_item
- unit_canonical
- title_clean
- content_clean
- published_at_normalized
- images_cleaned

### 5.3 Dedupe agent
Input: danh sách clean_item
Output: dedupe_result
- keep_item_ids
- merge_map: item_id -> primary_id
- reason

### 5.4 Classifier agent
Input: clean_item
Output: labels
- category
- priority_score
- tags

### 5.5 Writer agent
Input: clean_item, labels, style_guide
Output: draft_item
- title
- bullets: 2 to 4 gạch đầu dòng
- short_body: 2 to 5 câu
- source_url
- credit_unit

### 5.6 Fact-checker agent
Input: clean_item, draft_item
Output: warnings
- warning_type: mismatch_date, mismatch_number, mismatch_location, ambiguous, missing_source
- field
- expected_from_source
- found_in_draft
- evidence_excerpt
- suggestion

### 5.7 Image agent
Input: clean_item images, draft_item
Output: image_selection
- selected_image_id
- caption_vi
- alt_text_vi
- ocr_text, optional
- quality_flags: blurry, too_much_text, screenshot, low_resolution
- relevance_score

### 5.8 Renderer
Input: newsletter_json, template_docx
Output: newsletter_docx_path

### 5.9 Scheduler
Input: approved newsletter, recipients config, send time policy
Output: send_plan
- subject
- recipients
- send_at
- attachment_path
- status

## 6. Fact-check grounded, cách làm thực dụng
1. Trích facts từ content_clean, gồm ngày, giờ, địa điểm, số liệu, tên chương trình, tên giải.
2. Trích facts từ draft_item.
3. So khớp theo rule, ưu tiên exact match cho số, ngày, giờ, địa điểm.
4. Nếu lệch, gắn warning kèm evidence_excerpt từ nguồn.
5. Rule chặn auto-send nếu còn warning mức cao.

## 7. Xử lý chính tả, chuẩn hoá tên riêng
- Tầng kỹ thuật: LanguageTool, từ điển nội bộ tên riêng, viết tắt, chuẩn chính tả thương hiệu.
- Tầng AI: Writer agent rewrite theo style guide, giữ nguyên fact đã khoá.

## 8. Template DOCX, ảnh đính kèm
- Template DOCX giữ nguyên, chỉ thay data.
- Ảnh được tải về, resize theo quy chuẩn, nén để tối ưu dung lượng email.
- Nếu ảnh không đạt chất lượng, Image agent gắn cờ, đề xuất ảnh khác.

## 9. Dashboard duyệt
Các màn hình tối thiểu
- Inbox tin: filter theo đơn vị, chuyên mục, mức cảnh báo.
- Preview newsletter: xem theo thứ tự, kéo thả reorder.
- Chi tiết tin: xem draft, warnings, evidence_excerpt, ảnh chọn.
- Approve, Reject, Hold.

## 10. Tự động gửi mail theo lịch
- Tạo draft email trong hòm FE News.
- Chỉ gửi tự động khi trạng thái Approved.
- Chặn gửi khi warnings mức cao chưa được xử lý.
- Lưu log gửi, lưu bản DOCX đã gửi.

## 11. Gợi ý triển khai kỹ thuật
- Backend API: FastAPI
- Job queue: Celery, Redis
- DB: PostgreSQL, pgvector nếu cần similarity
- Crawler: requests, BeautifulSoup, Playwright khi cần dynamic
- DOCX render: python-docx
- Email: IMAP để đọc, SMTP hoặc Google Workspace API để tạo draft, gửi
- Observability: log tập trung, trace theo job id

## 12. Lộ trình triển khai
Phase 1, 2 đến 4 tuần
- Collector website, email
- Writer, spellcheck
- Renderer DOCX
- Dashboard preview cơ bản

Phase 2, 2 đến 3 tuần
- Facebook integration
- Dedupe, classify
- Workflow duyệt, audit log

Phase 3, 2 đến 4 tuần
- Grounded fact-check, warnings
- Auto schedule send, guardrails
- Image agent caption, OCR poster

## 13. Link tải model, tài liệu
```text
Model Qwen2.5-VL-7B-Instruct (Hugging Face):
https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct

Bản AWQ 4-bit, nhẹ VRAM hơn:
https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct-AWQ

Tài liệu Transformers cho Qwen2.5-VL:
https://huggingface.co/docs/transformers/model_doc/qwen2_5_vl
```

