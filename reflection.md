# Reflection — Hackathon AI Tutor 
# Nhóm 05 - 402 - Day 06 - Tran Ngoc Huy - 2A202600298

## 1. Role cụ thể trong nhóm

**AI Prompt Engineer & Backend Integration** — chịu trách nhiệm thiết kế toàn bộ hệ thống prompt giao tiếp với LLM (OpenAI / Gemini), đảm bảo các tính năng AI (chat, quiz, hint, summary) hoạt động đúng hành vi và an toàn cho học sinh phổ thông.

---

## 2. Phần phụ trách cụ thể

| Output | Mô tả |
|---|---|
| `prompts/chat.py` | `CHAT_SYSTEM` + `CHAT_PROMPT` — gia sư AI trả lời dựa trên RAG context, trích dẫn nguồn tài liệu, phân biệt rõ thông tin từ tài liệu vs. kiến thức chung |
| `prompts/hint.py` | `HINT_SYSTEM` + `HINT_PROMPT` — hệ thống gợi ý 3 cấp độ theo phương pháp Socratic, KHÔNG đưa đáp án trực tiếp để học sinh tự suy luận |
| `prompts/quiz.py` | `QUIZ_SYSTEM` / `QUIZ_PROMPT` (tạo câu hỏi tự luận có Bloom level + 3 hint lồng trong JSON) + `EVALUATE_SYSTEM` / `EVALUATE_PROMPT` (chấm điểm 0-10 kèm nhận xét) |
| `prompts/summary.py` | Pipeline Map-Reduce 3 tầng: `SUMMARY_PROMPT` (tài liệu ngắn) → `SECTION_SUMMARY_PROMPT` (từng chunk) → `MERGE_SUMMARY_PROMPT` (tổng hợp toàn bộ), giải quyết giới hạn context window với tài liệu dài |

---

## 3. SPEC: phần mạnh nhất và yếu nhất

**Mạnh nhất — `hint.py` (Socratic Hint)**

Thiết kế 3 cấp độ gợi ý rõ ràng (hướng suy nghĩ → thu hẹp phạm vi → gần đáp án) bám đúng nguyên lý sư phạm. Prompt ngắn gọn, ít token, nhưng output nhất quán vì constraint "KHÔNG đưa đáp án trực tiếp" được đặt ngay system message — LLM hiểu và giữ nguyên qua nhiều lần gọi.

**Yếu nhất — `summary.py` (Map-Reduce pipeline)**

Phần `MERGE_SUMMARY_PROMPT` chưa có cơ chế kiểm soát số lượng key_points thực tế trả về — prompt yêu cầu "5-10 ý" nhưng LLM thường trả về đúng 5 hoặc co cụm lại, bỏ sót ý ở chunk giữa tài liệu. Chưa có fallback nếu một section summary bị lỗi JSON format thì toàn bộ merge bị ảnh hưởng.

---

## 4. Đóng góp cụ thể khác (ngoài viết prompt)

- **Test prompt thủ công**: Dùng Postman gọi trực tiếp endpoint `/quiz/generate` và `/chat` với 3 loại tài liệu khác nhau (PDF slide, DOCX văn bản dài, TXT thuần) để kiểm tra output JSON hợp lệ trước khi frontend tích hợp.
- **Support frontend**: Giải thích cấu trúc JSON trả về của `QUIZ_PROMPT` (có trường `bloom_level`, `source_ref`, `hints` là array 3 phần tử) để teammate viết TypeScript type đúng.
- **Phát hiện và sửa lỗi logic backend — AI agent chỉ đọc file đầu tiên**: Khi test với session có nhiều tài liệu được upload, phát hiện AI chỉ tóm tắt và trả lời dựa trên nội dung file đầu tiên, hoàn toàn bỏ qua các file còn lại. Sau khi trace code, xác định nguyên nhân: frontend luôn truyền `document_id` của file đầu tiên (thay vì `null`) vào tất cả request summary/chat/quiz. Trong `rag_service.py`, hàm `get_all_chunks(session_id, doc_id)` và `query_chunks(session_id, query, doc_id=doc_id)` đều filter theo `where={"doc_id": doc_id}` nếu `doc_id` khác `None` — dẫn đến ChromaDB chỉ trả về chunk của 1 file duy nhất. Fix: sửa frontend để truyền `document_id=null` khi muốn AI làm việc trên toàn bộ tài liệu của session, và điều chỉnh `generate_summary` / `chat_with_documents` để khi `document_id` là `None` thì gọi `get_all_chunks(session_id, doc_id=None)` — lúc này `where=None` nên ChromaDB trả về toàn bộ chunks của session.

---

## 5. Một điều học được trong hackathon mà trước đó chưa biết

**Hackathon không chỉ là cuộc thi code — đó là môi trường học cô đặc nhất tôi từng trải qua.**

- **Làm việc nhóm dưới áp lực khác hoàn toàn so với bài nhóm trên lớp**: Trong hackathon, mọi người phải tự phân chia việc thực sự (không có giảng viên chia), quyết định nhanh mà không có thời gian họp dài, và chấp nhận code của nhau ngay cả khi chưa hoàn hảo để tiến lên. Tôi mới hiểu tại sao các công ty coi kinh nghiệm hackathon là tín hiệu tốt khi tuyển dụng.

- **Prototype > perfect**: Sản phẩm cuối hackathon không bao giờ hoàn chỉnh — nhưng phải chạy được và demo được. Đây là tư duy "ship it" mà tôi chưa từng được luyện trong trường. Cảm giác có một thứ thực sự chạy được sau vài tiếng còn có giá trị hơn nhiều bài tiểu luận.

- **Học từ người khác cực kỳ nhanh**: Trong thời gian ngắn, tôi tiếp xúc với cách người khác debug, cách họ dùng AI, cách họ đọc error log — những thứ không có trong giáo trình. Hackathon là nơi tacit knowledge được transfer nhanh nhất.

---

## 6. Nếu làm lại, đổi gì?

**Thêm output validation schema ngay trong prompt từ đầu.**

Cụ thể: định nghĩa JSON schema chặt trong system message (ví dụ: `hints` phải là array đúng 3 phần tử, `score` phải là integer 0-10, `confidence` phải là float) và thêm instruction "Nếu không đủ thông tin để điền một trường, trả về null thay vì bỏ trống trường". Thực tế tôi chỉ viết schema trong comment Python — khi LLM trả về thiếu trường, backend crash và mất 30 phút debug trong khi deadline gần. Nếu làm lại sẽ dùng structured output (Pydantic + instructor library) thay vì parse JSON thủ công.

---

## 7. AI giúp gì? AI sai/mislead ở đâu?

**AI giúp:**

- **Vibe coding toàn bộ codebase**: Toàn bộ backend (FastAPI routers, services, models, RAG pipeline) và phần lớn frontend (Next.js components, Zustand stores, TypeScript types) được AI generate từ mô tả yêu cầu bằng tiếng Việt. Không có AI, nhóm không thể xây dựng hệ thống ở quy mô này trong thời gian hackathon.
- **Code đầy đủ từng chức năng**: Từ `document_processor.py` (extract PDF/DOCX), `rag_service.py` (ChromaDB integration), `llm_router.py` (OpenAI/Gemini fallback) đến toàn bộ UI chat, quiz, hint — AI viết code chạy được ngay lần đầu cho phần lớn các module.

**AI sai/mislead:**

- **Tạo ra lỗi logic backend nghiêm trọng — AI agent chỉ đọc file đầu tiên**: Đây là lỗi nặng nhất trong hackathon. AI generate toàn bộ backend nhưng tạo ra bug: trong `rag_service.py`, hàm `get_all_chunks` và `query_chunks` đều có tham số `doc_id` để filter theo 1 tài liệu cụ thể. Đồng thời AI generate frontend luôn truyền `document_id` của file đầu tiên được upload vào mọi request (summary, chat, quiz) thay vì truyền `null` khi muốn dùng toàn bộ tài liệu. Kết quả: dù giáo viên upload 3 file, AI chỉ tóm tắt và trả lời từ file thứ nhất — lỗi hoàn toàn không rõ ràng khi test với 1 file.

