# TOEIC Visual Vocabulary

Website học từ vựng TOEIC theo chủ đề, nhấp vào từ trên hình để nghe phát âm. Triển khai trực tiếp từ nhánh main trên Vercel, Framework Preset = Other, không cần build command, API key hoặc biến môi trường.

## Dữ liệu
- index.html: giao diện, tìm kiếm, điều hướng, tiến độ lưu trên trình duyệt.
- data/catalog.json: danh mục tất cả ngày và từ (bao gồm priorWords để tránh lặp với bài Daily Life cũ). Mỗi day có day, date (YYYY-MM-DD), title, vi, scenes. Mỗi scene có path, title, vi, words [{en,vi}].
- data/day-NNN/scene-NN.json: chi tiết mỗi hình và 5 từ. Mỗi scene có title, vi, image (data JPEG URI), positions ([[x,y], ...]), words [[English, IPA, POS, meaningVN, exampleEN, exampleVN, wordAudioDataURI, exampleAudioDataURI], ...].

Thêm đúng 1 day mới (10 scene, 50 từ) vào catalog, và 10 file JSON mới. Giữ nguyên các bài cũ; không lặp từ headword (kiểm tra toàn bộ catalog.days và priorWords). Commit các file mới và catalog cùng một commit, không ghi đè lịch sử.
