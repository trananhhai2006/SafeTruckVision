[![TAH · SafeTruckVision · Computer vision](https://raw.githubusercontent.com/trananhhai2006/trananhhai2006/main/assets/banners/SafeTruckVision-v3.svg)](https://github.com/trananhhai2006)

## SafeTruckVision · Research prototype

Detect people and motorcycles in truck blind spots. **MAN TruckScenes · ROI warning study.**

### Problem and objective

A detector can find an object without telling the driver whether it occupies a blind spot. The research goal is to separate those two decisions.

| Project overview | Implementation |
| --- | --- |
| Dataset and inputs | MAN TruckScenes camera frames and projected annotations. Keep the source data local. |
| Method and architecture | Project 3D labels into image space → train a detector → compare detections with configured regions of interest. |
| Technology stack | YOLOv8 · OpenCV · Python |
| Repository structure | [notebooks](notebooks) · [src/data_conversion](src/data_conversion) · [src/inference](src/inference) |

### Installation and usage

Install with `python -m pip install -r requirements.txt` on Python 3.10+. Check the video and weights in `src/inference/run_demo.py` before running `python src/inference/run_demo.py`.

### Experimental results, limitations and next steps

No verified warning latency or detection score is reported. Evaluate missed road users and false alerts by camera and lighting condition.

**Author and project context** · [Tran Anh Hai](https://github.com/trananhhai2006) · Computer vision. Group project. See the original Vietnamese documentation below for scope and credits.

---

# (NCKH 202X) Hệ thống Cảnh báo Điểm mù cho Xe tải sử dụng Computer Vision

| Tổng quan | SafeTruckVision |
| --- | --- |
| Kiến trúc | Dự án nghiên cứu cách phát hiện xe máy và người đi bộ trong vùng điểm mù của xe tải từ dữ liệu MAN TruckScenes. |
| Kết quả thực nghiệm | README chưa công bố độ chính xác phát hiện hoặc độ trễ cảnh báo. |
| Bắt đầu | Cài thư viện bằng `python -m pip install -r requirements.txt`. Kiểm tra nguồn video, trọng số trong `src/inference/run_demo.py` và vùng quan sát trong `src/configs/roi_definitions.json` trước khi chạy demo. |

Đây là dự án NCKH của nhóm với mục tiêu phát hiện các đối tượng (xe máy, người đi bộ) trong vùng điểm mù của xe tải bằng YOLOv8 và bộ dữ liệu MAN TruckScenes.



---

## 1. Cài đặt Môi trường

Dự án này sử dụng Python 3.10+.

**Bước 1: cây thư mục dự án**
```text
SafeTruckVision/
│
├── .gitignore          # File cấu hình để Git bỏ qua các thư mục
├── README.md           # File hướng dẫn tổng quan về project
├── requirements.txt    # Danh sách các thư viện Python cần cài
│
├── data/
│   ├── raw/            # Nơi chứa dataset GỐC (MAN TruckScenes mini 11GB)
│   └── processed/      # Nơi chứa dữ liệu đã CHUYỂN ĐỔI sang định dạng YOLO
│       ├── images/
│       │   ├── train/  # Ảnh cho tập huấn luyện
│       │   └── val/    # Ảnh cho tập kiểm thử
│       ├── labels/
│       │   ├── train/  # Nhãn (file .txt) cho tập huấn luyện
│       │   └── val/    # Nhãn (file .txt) cho tập kiểm thử
│       └── data.yaml   # File config cho YOLOv8 biết đường dẫn và tên các lớp
│
├── notebooks/          # Nơi chứa các file Jupyter Notebook để khám phá, thử nghiệm
│
├── runs/               # Nơi YOLOv8 tự động lưu kết quả (weights, biểu đồ)
│
├── src/                # Nơi chứa TOÀN BỘ mã nguồn Python chính
│   ├── __init__.py
│   │
│   ├── configs/
│   │   └── roi_definitions.json  # File JSON để lưu tọa độ các vùng điểm mù (ROI)
│   │
│   ├── data_conversion/          # Module QUAN TRỌNG: Chuyển đổi MAN -> YOLO
│   │   ├── __init__.py
│   │   ├── main_converter.py     # Script chính để chạy chuyển đổi 3D -> 2D
│   │   └── utils_projection.py   # Các hàm toán học (chiếu, chuẩn hóa)
│   │
│   ├── inference/                # Module chạy demo (sản phẩm)
│   │   ├── __init__.py
│   │   ├── run_demo.py           # Script để chạy model trên video/webcam
│   │   └── roi_analysis.py       # Code logic kiểm tra va chạm với vùng ROI
│   │
│   └── training/                 # Module huấn luyện
│       ├── __init__.py
│       └── train.py              # Script để bắt đầu quá trình train YOLOv8
│
└── venv/
```
