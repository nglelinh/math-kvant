# Tạp chí Kvant (`math-kvant`)

Kho số hóa các số **Tạp chí Toán – Lý Kvant (Квант)** của Nga sang định dạng Markdown + MathJax + SVG trên nền tảng Jekyll & Cloudflare Pages.

## Cấu trúc thư mục

- `kvant/`: Các số tạp chí đã số hóa (mỗi số một thư mục `kvant/<năm>-<số>/`).
- `assets/kvant/covers/`: Ảnh bìa các số tạp chí (định dạng WebP).
- `assets/kvant/figures/`: Hình vẽ minh họa dạng vector SVG.
- `_data/kvant_issues.yml`: Danh mục các số tạp chí và mục lục bài viết.
- `tools/check_latex.py`: Công cụ kiểm tra cú pháp công thức LaTeX/MathJax.

## Kiểm tra chất lượng

```bash
python3 tools/check_latex.py --root kvant --quiet
```
