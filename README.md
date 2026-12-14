# Tự xây MCP Server & MCP Client: Quản lý đơn hàng shop online

Dự án xây một **MCP server** riêng cho nghiệp vụ quản lý đơn hàng của shop thời trang online, rồi cho agent dùng server đó theo **hai cách**:
1. Qua `mcp_servers`: SDK tự lo kết nối
2. Qua **MCP client tự viết**: hiểu điều SDK đang làm thay bạn

Xây bằng **OpenAI Agents SDK** + **MCP Python SDK (FastMCP)**, chạy **miễn phí, không cần API key**: model **Qwen3 14B** qua **Ollama** trên GPU Kaggle.

---

## Nội dung thư mục

| File | Vai trò |
|---|---|
| `mcp_order_management.ipynb` | Notebook chính: cài môi trường, chạy agent với MCP server, tự viết client |
| `donhang.py` | **Business logic**: lớp `QuanLyDonHang` thao tác với SQLite (`donhang.db`) |
| `donhang_server.py` | **MCP server**: bọc business logic thành 5 tool + 1 resource |
| `donhang_client.py` | **MCP client tự viết**: liệt kê tool, gọi tool, đọc resource, chuyển tool sang định dạng Agents SDK |

Notebook tự tạo lại 3 file `.py` bằng `%%writefile`, nên trên Kaggle **chỉ cần import notebook**, không phải upload file nào thêm.

---

## Kiến trúc

```
┌────────────────────┐     MCP (stdio)     ┌──────────────────────┐      ┌──────────────┐     ┌────────────┐
│ Agent (Agents SDK) │ ◄─────────────────► │ donhang_server.py    │ ───► │ donhang.py   │ ──► │ donhang.db │
│  - mcp_servers=[…] │                     │ (FastMCP: tools,     │      │ QuanLyDonHang│     │  (SQLite)  │
│  - hoặc tools=[…]  │                     │  resource)           │      │ (logic thuần)│     └────────────┘
└────────────────────┘                     └──────────────────────┘      └──────────────┘
```

**Tách biệt business logic khỏi MCP:** `donhang.py` là Python thuần, không biết gì về MCP hay agent. `donhang_server.py` chỉ là lớp mỏng "bọc" logic đó lại. Nhờ vậy:
- Logic test được trực tiếp bằng Python, không cần agent.
- Logic dùng lại được ở nơi khác (web app, script, API…).
- Đổi giao thức (MCP sang REST…) không phải sửa logic.

---

## MCP server: 3 thành phần

Một MCP server có thể cung cấp 3 loại thành phần. Dự án này dùng 2 loại:

| Thành phần | Là gì | Ai quyết định dùng | Trong dự án |
|---|---|---|---|
| **Tools** | Hàm agent gọi được, có thể thay đổi dữ liệu | Model tự quyết | 5 tool (bên dưới) |
| **Resources** | Dữ liệu chỉ đọc, truy cập qua URI | Ứng dụng / người dùng | `donhang://shop/{ten_khach}`: lịch sử mua hàng |
| **Prompts** | Mẫu prompt dựng sẵn | Người dùng chọn | Không dùng |

### 5 tool

| Tool | Chức năng |
|---|---|
| `tao_don_hang` | Tạo đơn mới (khách, sản phẩm, số lượng, đơn giá, ghi chú) |
| `cap_nhat_trang_thai_don` | Đổi trạng thái: `cho_xac_nhan` → `dang_xu_ly` → `dang_giao` → `da_giao` / `da_huy` |
| `xem_chi_tiet_don` | Xem chi tiết một đơn theo mã |
| `danh_sach_don_hang` | Liệt kê đơn, lọc theo khách hoặc trạng thái |
| `bao_cao_doanh_thu` | Tổng doanh thu và số đơn (bỏ đơn đã huỷ), lọc theo khoảng ngày |

### Viết tool với FastMCP

```python
mcp = FastMCP("quan_ly_don_hang")

@mcp.tool()
async def tao_don_hang(khach_hang: str, san_pham: str, so_luong: int, don_gia: float, ghi_chu: str = "") -> dict:
    """Tạo một đơn hàng mới cho khách hàng.

    Args:
        khach_hang: Tên khách hàng đặt hàng
        ...
    """
    return QuanLyDonHang.tao_don(...)
```

FastMCP tự sinh **JSON schema** từ type hint và docstring. Model đọc schema này để biết cách gọi tool, nên docstring cần ghi rõ ý nghĩa và giá trị hợp lệ của từng tham số.

---

## Cấu trúc notebook

| Phần | Nội dung |
|---|---|
| **Thiết lập môi trường** | Cài thư viện, Ollama, tải `qwen3:14b`, tạo biến `model`, tạo 3 file `.py` |
| Tạo dữ liệu mẫu | Xoá DB cũ, tạo 3 đơn bằng Python trực tiếp |
| Khám phá server | Liệt kê 5 tool, xem JSON schema của `tao_don_hang` |
| Agent quản lý đơn | Agent nhận 4 việc: xem đơn, cập nhật trạng thái, tạo đơn mới, báo cáo doanh thu |
| Kiểm chứng | Đọc thẳng SQLite để xác nhận agent đã thay đổi dữ liệu thật |
| MCP client tự viết | Liệt kê tool, gọi tool thủ công, chuyển tool sang `FunctionTool` |
| Agent dùng tool từ client | Agent dùng `tools=[…]` thay vì `mcp_servers=[…]` |
| So sánh | 3 cách đưa hàm Python cho agent |

---

## Ba cách đưa một hàm Python cho agent

| | `@function_tool` | MCP server + `mcp_servers` | MCP server + client tự viết |
|---|---|---|---|
| Code | `Agent(tools=[ham])` | `Agent(mcp_servers=[server])` | `Agent(tools=await lay_tools_openai())` |
| Dùng lại ở nơi khác | Không | Có, mọi client hỗ trợ MCP | Có |
| Ai quản lý kết nối server | (không có server) | SDK tự lo | Bạn tự lo |
| Khi nào dùng | Tool nội bộ, dự án nhỏ | Chia sẻ tool, production, nhiều nơi dùng | Framework không hỗ trợ MCP; học cơ chế bên dưới |

**Khi nào thật sự cần tự xây MCP server?** Khi cùng một bộ tool cần dùng ở **nhiều nơi** (nhiều agent, Claude Desktop, Cursor, framework khác…). Nếu tool chỉ phục vụ một agent trong một dự án thì `@function_tool` đơn giản hơn nhiều.

### MCP client làm gì bên dưới

```python
async with stdio_client(params) as streams:          # 1. khởi động server như tiến trình con
    async with mcp.ClientSession(*streams) as session:
        await session.initialize()                    # 2. bắt tay (handshake)
        tools = await session.list_tools()            # 3. hỏi server có những tool nào
        result = await session.call_tool(ten, args)   # 4. gọi tool, nhận kết quả
```

`lay_tools_openai()` lấy từng MCP tool, bọc thành `FunctionTool` của Agents SDK: dùng `inputSchema` làm schema và `goi_tool()` làm hàm thực thi. Đây chính là việc `mcp_servers=[…]` tự động làm.

---

## Hướng dẫn chạy trên Kaggle

1. Vào [kaggle.com/code](https://www.kaggle.com/code), chọn **New Notebook**, rồi **File → Import Notebook** và chọn `mcp_order_management.ipynb`.
2. Ở panel bên phải, mục **Settings**:
   - **Accelerator**: `GPU T4 x2`
   - **Internet**: `On`
3. Bấm **Run All**, hoặc **Save Version → Save & Run All (Commit)** để chạy nền.

> ⏳ Lần đầu mất khoảng 5–10 phút để cài Ollama và tải model (~9GB). Qwen3 "suy nghĩ" trước mỗi lần gọi tool nên mỗi lượt agent chậm hơn một chút. **Đừng bấm Cancel Run** khi đang chờ.

### Chạy trên máy local

Phần MCP server và client **không cần GPU** và chạy được trên máy yếu:

```bash
pip install openai-agents "mcp<2"
python -c "import asyncio; from donhang_client import liet_ke_tools; print([t.name for t in asyncio.run(liet_ke_tools())])"
```

Chỉ phần agent mới cần model (Ollama có GPU, hoặc dịch vụ LLM online).

---

## Xử lý lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| `'Tool' object has no attribute 'inputSchema'` | Thư viện `mcp` bản 2.x đổi tên thành `input_schema` | Notebook đã cài `"mcp<2"`; nếu vẫn lỗi: Restart session rồi Run All |
| `ModuleNotFoundError: donhang` | Chưa chạy các cell `%%writefile` | Chạy lại phần Thiết lập môi trường |
| `Timed out while waiting for response` | Server khởi động chậm lần đầu | Chạy lại cell |
| `ollama ps` hiện `CPU` | Chưa bật GPU | Settings → Accelerator → GPU T4 x2, rồi Restart session |
| Agent báo đã làm nhưng DB không đổi | Model "kể" thay vì gọi tool thật | Cell kiểm chứng SQLite sẽ phát hiện (`⚠`); chạy lại cell agent |
| Mã đơn trùng / lỗi `UNIQUE constraint` | Mã đơn tạo theo giây (`DH%Y%m%d%H%M%S`), tạo 2 đơn trong cùng 1 giây sẽ trùng | Notebook đã `time.sleep(1)` giữa các đơn mẫu; nếu agent tạo nhiều đơn liên tiếp, chạy lại |

### Lưu ý về resource

Resource `donhang://shop/{ten_khach}` nhận tên khách ở dạng đã mã hoá URL (dấu cách thành `%20`). Vì vậy tra tên có dấu cách như `Le Van C` sẽ không tìm thấy đơn. Notebook không dùng resource này nên không ảnh hưởng. Nếu muốn dùng, thêm `urllib.parse.unquote(ten_khach)` ở đầu hàm `xem_lich_su_khach` trong `donhang_server.py`.
