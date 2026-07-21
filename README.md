# 🔥 MediaCrawler - Trình thu thập dữ liệu nền tảng tự truyền thông 🕷️

<div align="center">

### 🤝 Đặc biệt cảm ơn nhà tài trợ Bạch Kim

<a href="https://www.browseract.com/?co-from=mediacrawler&redirect=https://github.com/browser-act/skills/tree/main" target="_blank">
  <img src="docs/static/images/browseract.png" alt="BrowserAct" width="400">
</a>

<br>

<a href="https://www.browseract.com/?co-from=mediacrawler&redirect=https://github.com/browser-act/skills/tree/main" target="_blank">
<small>BrowserAct là công cụ tự động hóa trình duyệt dành cho AI Agent, hỗ trợ đối phó với cơ chế chặn bot, cho phép con người tiếp quản khi bị chặn, cô lập song song nhiều tác vụ và quản lý độc lập nhiều tài khoản, giúp Agent hoàn thành các tác vụ web thực tế một cách ổn định hơn.</small>
</a>

</div>

---

<div align="center">

<a href="https://trendshift.io/repositories/8291" target="_blank">
  <img src="https://trendshift.io/api/badge/repositories/8291" alt="NanmiCoder%2FMediaCrawler | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/>
</a>

[![GitHub Stars](https://img.shields.io/github/stars/NanmiCoder/MediaCrawler?style=social)](https://github.com/NanmiCoder/MediaCrawler/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/NanmiCoder/MediaCrawler?style=social)](https://github.com/NanmiCoder/MediaCrawler/network/members)
[![GitHub Issues](https://img.shields.io/github/issues/NanmiCoder/MediaCrawler)](https://github.com/NanmiCoder/MediaCrawler/issues)
[![GitHub Pull Requests](https://img.shields.io/github/issues-pr/NanmiCoder/MediaCrawler)](https://github.com/NanmiCoder/MediaCrawler/pulls)
[![License](https://img.shields.io/github/license/NanmiCoder/MediaCrawler)](https://github.com/NanmiCoder/MediaCrawler/blob/main/LICENSE)
[![Tiếng Việt](https://img.shields.io/badge/🇻🇳_Tiếng_Việt-Hiện_tại-blue)](README.md)
[![中文](https://img.shields.io/badge/🇨🇳_中文-Available-green)](README_cn.md)
[![English](https://img.shields.io/badge/🇺🇸_English-Available-green)](README_en.md)
[![Español](https://img.shields.io/badge/🇪🇸_Español-Available-green)](README_es.md)
</div>



> **Tuyên bố miễn trừ trách nhiệm:**
> 
> Vui lòng chỉ sử dụng kho lưu trữ này với mục đích học tập ⚠️⚠️⚠️⚠️, [các vụ án vi phạm pháp luật liên quan đến crawler](https://github.com/HiddenStrawberry/Crawler_Illegal_Cases_In_China)  <br>
>
> Toàn bộ nội dung trong kho lưu trữ này chỉ dùng cho mục đích học tập và tham khảo, nghiêm cấm sử dụng cho mục đích thương mại. Không cá nhân hay tổ chức nào được phép sử dụng nội dung của kho lưu trữ này cho mục đích bất hợp pháp hoặc xâm phạm quyền và lợi ích hợp pháp của người khác. Các kỹ thuật crawler được đề cập trong kho lưu trữ này chỉ dùng để học tập và nghiên cứu, không được dùng để thu thập dữ liệu quy mô lớn trên các nền tảng khác hoặc thực hiện các hành vi bất hợp pháp khác. Kho lưu trữ này không chịu bất kỳ trách nhiệm pháp lý nào phát sinh từ việc sử dụng nội dung của nó. Việc sử dụng nội dung trong kho lưu trữ này đồng nghĩa với việc bạn đồng ý với toàn bộ điều khoản và điều kiện của tuyên bố miễn trừ trách nhiệm này.
>
> Nhấp để xem tuyên bố miễn trừ trách nhiệm chi tiết hơn. [Nhấp để chuyển đến](#disclaimer)




## 📖 Giới thiệu dự án

Một **công cụ thu thập dữ liệu tự truyền thông đa nền tảng** mạnh mẽ, hỗ trợ thu thập thông tin công khai từ các nền tảng phổ biến như Xiaohongshu (RED), Douyin, Kuaishou, Bilibili, Weibo, Tieba, Zhihu, v.v.

### 🔧 Nguyên lý kỹ thuật

- **Công nghệ cốt lõi**: Dựa trên framework tự động hóa trình duyệt [Playwright](https://playwright.dev/) để đăng nhập và lưu trạng thái đăng nhập
- **Không cần dịch ngược JS**: Tận dụng ngữ cảnh trình duyệt đã lưu trạng thái đăng nhập, lấy các tham số chữ ký thông qua biểu thức JS
- **Ưu điểm nổi bật**: Không cần dịch ngược các thuật toán mã hóa phức tạp, giảm đáng kể rào cản kỹ thuật


## ✨ Tính năng
| Nền tảng   | Tìm theo từ khóa | Thu thập theo ID bài viết | Bình luận cấp 2 | Trang cá nhân creator | Cache trạng thái đăng nhập | Proxy IP pool | Tạo word cloud bình luận |
| ------ | ---------- | -------------- | -------- | -------------- | ---------- | -------- | -------------- |
| Xiaohongshu | ✅          | ✅              | ✅        | ✅              | ✅          | ✅        | ✅              |
| Douyin   | ✅          | ✅              | ✅        | ✅              | ✅          | ✅        | ✅              |
| Kuaishou   | ✅          | ✅              | ✅        | ✅              | ✅          | ✅        | ✅              |
| Bilibili   | ✅          | ✅              | ✅        | ✅              | ✅          | ✅        | ✅              |
| Weibo   | ✅          | ✅              | ✅        | ✅              | ✅          | ✅        | ✅              |
| Tieba   | ✅          | ✅              | ✅        | ✅              | ✅          | ✅        | ✅              |
| Zhihu   | ✅          | ✅              | ✅        | ✅              | ✅          | ✅        | ✅              |



<strong>MediaCrawlerPro chính thức ra mắt! Mã nguồn mở không dễ dàng, hoan nghênh đăng ký ủng hộ</strong>

> Tập trung vào việc học hỏi thiết kế kiến trúc của các dự án hoàn thiện, không chỉ là kỹ thuật crawler — tư duy thiết kế mã nguồn của phiên bản Pro cũng rất đáng để nghiên cứu sâu!

Ưu điểm cốt lõi của [MediaCrawlerPro](https://github.com/MediaCrawlerPro) so với phiên bản mã nguồn mở:

#### 🎯 Nâng cấp tính năng cốt lõi
- ✅ **Agent phân tích nội dung tự truyền thông** (tính năng mới)
- ✅ **Tiếp tục crawl từ điểm dừng** (tính năng trọng điểm)
- ✅ **Hỗ trợ nhiều tài khoản + Proxy IP pool** (tính năng trọng điểm)
- ✅ **Loại bỏ phụ thuộc Playwright**, sử dụng đơn giản hơn
- ✅ **Hỗ trợ đầy đủ môi trường Linux**

#### 🏗️ Tối ưu thiết kế kiến trúc
- ✅ **Tái cấu trúc mã nguồn**, dễ đọc và dễ bảo trì hơn (tách rời logic chữ ký JS)
- ✅ **Chất lượng mã nguồn cấp doanh nghiệp**, phù hợp để xây dựng dự án crawler lớn
- ✅ **Thiết kế kiến trúc hoàn hảo**, khả năng mở rộng cao, giá trị học tập mã nguồn lớn hơn

#### 🎁 Tính năng bổ sung
- ✅ **Ứng dụng desktop tải video tự truyền thông** (phù hợp để học phát triển full-stack)
- ✅ **Đề xuất luồng thông tin trang chủ đa nền tảng** (HomeFeed)
- ✅ **Hỗ trợ AI Agent Skill** ([OpenClaw](https://openclaw.ai/) 🦞 / Claude Code / Cursor cài đặt một nhấp, để Agent tự động crawl dữ liệu)
- [ ] **AI Agent phân tích bình luận đang được phát triển 🚀🚀**

Nhấp để xem: [Trang chủ dự án MediaCrawlerPro](https://github.com/MediaCrawlerPro) để biết thêm chi tiết



## 🚀 Bắt đầu nhanh

> 💡 **Nếu dự án này hữu ích với bạn, hãy cho một ⭐ Star để ủng hộ nhé!**

## 📋 Yêu cầu tiên quyết

### 🚀 Cài đặt uv (khuyến nghị)

Trước khi thực hiện bước tiếp theo, hãy đảm bảo máy tính đã cài đặt uv:

- **Địa chỉ cài đặt**: [Hướng dẫn cài đặt chính thức của uv](https://docs.astral.sh/uv/getting-started/installation)
- **Kiểm tra cài đặt**: Nhập lệnh `uv --version` trong terminal, nếu hiển thị số phiên bản bình thường tức là đã cài đặt thành công
- **Lý do khuyến nghị**: uv là công cụ quản lý gói Python mạnh nhất hiện nay, tốc độ nhanh, giải quyết phụ thuộc chính xác

### 🟢 Cài đặt Node.js

Dự án phụ thuộc vào Node.js, vui lòng truy cập trang chính thức để tải và cài đặt:

- **Địa chỉ tải**: https://nodejs.org/en/download/
- **Yêu cầu phiên bản**: >= 16.0.0

### 📦 Cài đặt gói Python

```shell
# Vào thư mục dự án
cd MediaCrawler

# Dùng lệnh uv sync để đảm bảo tính nhất quán của phiên bản python và các gói phụ thuộc liên quan
uv sync
```

### 🌐 Cài đặt driver trình duyệt (tùy chọn)

> Nếu sử dụng chế độ CDP mặc định (kết nối với trình duyệt Chrome đã có), **không cần cài đặt driver trình duyệt**. Chỉ cần cài đặt khi dùng chế độ Playwright tiêu chuẩn.

```shell
# Chỉ cần cài đặt driver trình duyệt khi dùng chế độ Playwright tiêu chuẩn
uv run playwright install
```

### 🌍 Cấu hình trình duyệt Chrome (khuyến nghị)

Dự án mặc định sử dụng chế độ CDP để kết nối với trình duyệt Chrome sẵn có của người dùng, có thể tái sử dụng trạng thái đăng nhập, Cookie, extension... đã có sẵn của trình duyệt, **giảm đáng kể rủi ro bị phát hiện bởi cơ chế kiểm soát của nền tảng**.

Trước khi sử dụng cần:

1. **Cài đặt trình duyệt Chrome phiên bản mới nhất** (phiên bản >= 144), [địa chỉ tải](https://www.google.com/chrome/)
2. **Bật tính năng debug từ xa**: Nhập `chrome://inspect/#remote-debugging` vào thanh địa chỉ Chrome, tích chọn **"Allow remote debugging for this browser instance"**
3. Trang hiển thị `Server running at: 127.0.0.1:9222` tức là đã sẵn sàng

> 💡 **Gợi ý**: Sau khi chạy crawler, trình duyệt Chrome sẽ bật hộp thoại xác nhận, nhấp "Chấp nhận" là được. Chương trình sẽ đợi người dùng xác nhận, chỉ cần thao tác trong vòng 60 giây.
>
> Nếu không muốn dùng chế độ CDP, bạn có thể đặt `ENABLE_CDP_MODE = False` trong `config/base_config.py` để chuyển sang chế độ Playwright tiêu chuẩn.

## 🚀 Chạy chương trình crawler

```shell
# Xem các mục cấu hình tính năng trong config/base_config.py, có ghi chú bằng tiếng Trung

# Đọc từ khóa từ file cấu hình để tìm kiếm các bài viết liên quan và thu thập thông tin bài viết cùng bình luận
uv run main.py --platform xhs --lt qrcode --type search

# Đọc danh sách ID bài viết chỉ định từ file cấu hình để lấy thông tin bài viết và bình luận của bài viết chỉ định
uv run main.py --platform xhs --lt qrcode --type detail

# Mở APP tương ứng quét mã QR để đăng nhập

# Xem ví dụ sử dụng crawler cho các nền tảng khác, chạy lệnh dưới đây
uv run main.py --help
```

<details>
<summary>🖥️ <strong>Giao diện thao tác trực quan WebUI</strong></summary>

MediaCrawler cung cấp giao diện thao tác trực quan dựa trên Web, không cần dòng lệnh vẫn dễ dàng sử dụng các tính năng crawler.

#### Phát triển & gỡ lỗi (khuyến nghị)

Khi phát triển cần khởi động đồng thời dịch vụ API backend và server phát triển Vite frontend:

```shell
# Terminal 1: Khởi động API server (cổng mặc định 8080)
uv run uvicorn api.main:app --port 8080 --reload

# Terminal 2: Khởi động server phát triển frontend
cd webui
npm install
npm run dev        # Mặc định khởi động ở cổng 5173, proxy /api sang 8080
```

Sau khi khởi động thành công, truy cập `http://localhost:5173/` để mở giao diện WebUI.

> Lần mở đầu tiên sẽ tiến hành kiểm tra môi trường (gọi `/api/env/check`), hãy đảm bảo dịch vụ backend đã khởi động. Nếu kiểm tra thất bại, có thể nhấp «Bỏ qua kiểm tra» để tạm thời bỏ qua.

#### Build tài nguyên production

Nếu muốn phục vụ tài nguyên tĩnh WebUI trực tiếp qua API server, cần build frontend trước:

```shell
cd webui
npm install
npm run build      # Sản phẩm xuất ra api/webui/
```

Sau khi build xong, chỉ cần khởi động API server:

```shell
uv run uvicorn api.main:app --port 8080 --reload
```

Sau đó truy cập `http://localhost:8080` là được.

#### Tính năng của WebUI

- Cấu hình trực quan các tham số crawler (nền tảng, phương thức đăng nhập, loại thu thập, v.v.)
- Xem trạng thái chạy và log của crawler theo thời gian thực
- Xem trước và xuất dữ liệu

#### Xem trước giao diện

<img src="docs/static/images/img_8.png" alt="Xem trước giao diện WebUI">

</details>

<details>
<summary>🔗 <strong>Quản lý môi trường bằng venv gốc của Python (không khuyến nghị)</strong></summary>

#### Tạo và kích hoạt môi trường ảo Python

> Nếu crawl Douyin và Zhihu, cần cài đặt sẵn môi trường nodejs, phiên bản lớn hơn hoặc bằng `16` là được

```shell
# Vào thư mục gốc của dự án
cd MediaCrawler

# Tạo môi trường ảo
# Phiên bản python của tôi là: 3.11, các thư viện trong requirements.txt dựa trên phiên bản này
# Nếu là phiên bản python khác, có thể các thư viện trong requirements.txt không tương thích, cần tự giải quyết
python -m venv venv

# Kích hoạt môi trường ảo trên macOS & Linux
source venv/bin/activate

# Kích hoạt môi trường ảo trên Windows
venv\Scripts\activate
```

#### Cài đặt thư viện phụ thuộc

```shell
pip install -r requirements.txt
```

#### Cài đặt driver trình duyệt playwright

```shell
playwright install
```

#### Chạy chương trình crawler (môi trường gốc)

```shell
# Dự án mặc định không bật chế độ crawl bình luận, nếu cần bình luận hãy sửa biến ENABLE_GET_COMMENTS trong config/base_config.py
# Một số mục hỗ trợ khác cũng có thể xem tính năng trong config/base_config.py, có ghi chú bằng tiếng Trung

# Đọc từ khóa từ file cấu hình để tìm kiếm các bài viết liên quan và thu thập thông tin bài viết cùng bình luận
python main.py --platform xhs --lt qrcode --type search

# Đọc danh sách ID bài viết chỉ định từ file cấu hình để lấy thông tin bài viết và bình luận của bài viết chỉ định
python main.py --platform xhs --lt qrcode --type detail

# Mở APP tương ứng quét mã QR để đăng nhập

# Xem ví dụ sử dụng crawler cho các nền tảng khác, chạy lệnh dưới đây
python main.py --help
```

</details>


## 💾 Lưu trữ dữ liệu

MediaCrawler hỗ trợ nhiều phương thức lưu trữ dữ liệu, bao gồm CSV, JSON, JSONL, Excel, SQLite và cơ sở dữ liệu MySQL.

📖 **Xem hướng dẫn sử dụng chi tiết tại: [Hướng dẫn lưu trữ dữ liệu](docs/data_storage_guide.md)**


[🚀 MediaCrawlerPro chính thức ra mắt 🚀! Nhiều tính năng hơn, thiết kế kiến trúc tốt hơn! Mã nguồn mở không dễ dàng, hoan nghênh đăng ký ủng hộ!](https://github.com/MediaCrawlerPro)


## 💬 Nhóm trao đổi
- **Nhóm trao đổi WeChat**: [Nhấp để tham gia](https://nanmicoder.github.io/MediaCrawler/%E5%BE%AE%E4%BF%A1%E4%BA%A4%E6%B5%81%E7%BE%A4.html)
- **Tài khoản Bilibili**: [Theo dõi tôi](https://space.bilibili.com/434377496), chia sẻ kiến thức về AI và kỹ thuật crawler


## 💰 Giới thiệu nhà tài trợ

<table>
  <thead>
    <tr>
      <th width="220">Nhà tài trợ</th>
      <th align="left">Giới thiệu</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="middle">
        <a href="https://tikhub.io/?utm_source=github.com/NanmiCoder/MediaCrawler&utm_medium=marketing_social&utm_campaign=retargeting&utm_content=carousel_ad"><img src="docs/static/images/tikhub_banner_zh.png" width="180" alt="TikHub"></a>
      </td>
      <td valign="middle">
        <a href="https://tikhub.io/?utm_source=github.com/NanmiCoder/MediaCrawler&utm_medium=marketing_social&utm_campaign=retargeting&utm_content=carousel_ad">TikHub.io</a> cung cấp 900+ API dữ liệu ổn định cao, bao phủ 14+ nền tảng lớn trong và ngoài nước như TK, DY, XHS, Y2B, Ins, X, hỗ trợ API dữ liệu công khai đa chiều về người dùng, nội dung, sản phẩm, bình luận, v.v., kèm theo bộ dữ liệu có cấu trúc đã làm sạch hơn 40 triệu bản ghi. Dùng mã mời <code>cfzyejV9</code> để <a href="https://tikhub.io/?utm_source=github.com/NanmiCoder/MediaCrawler&utm_medium=marketing_social&utm_campaign=retargeting&utm_content=carousel_ad">đăng ký và nạp tiền</a>, bạn sẽ nhận thêm $2 tín dụng tặng.
      </td>
    </tr>
    <tr>
      <td align="center" valign="middle">
        <a href="https://www.atlascloud.ai/?utm_source=github&utm_medium=link&utm_campaign=mei%27da%27c%27rmeidacrawler"><img width="160" alt="Atlas Cloud" src="docs/static/images/atlas_cloud_logo_black.png#gh-light-mode-only"><img width="160" alt="Atlas Cloud" src="docs/static/images/atlas_cloud_logo_white.png#gh-dark-mode-only"></a>
      </td>
      <td valign="middle">
        <a href="https://www.atlascloud.ai/?utm_source=github&utm_medium=link&utm_campaign=mei%27da%27c%27rmeidacrawler">Atlas Cloud</a> là nền tảng suy luận AI toàn phương thức (all-modal), cho phép nhà phát triển truy cập API tạo video, tạo hình ảnh và LLM thông qua một API AI thống nhất, không cần duy trì riêng nhiều tích hợp nhà cung cấp, có thể gọi 300+ mô hình được tuyển chọn. Atlas Cloud mới ra mắt <a href="https://www.atlascloud.ai/console/coding-plan">ưu đãi coding plan</a>, mang lại ngân sách truy cập API tiết kiệm hơn cho nhà phát triển.
      </td>
    </tr>
    <tr>
      <td align="center" valign="middle">
        <a href="https://bloome.im/app?ref=NanmiCoder&utm_medium=github&utm_source=NanmiCoder-MediaCrawler-ivor-202607"><img src="docs/static/images/bloome_logo.png" width="180" alt="Bloome"></a>
      </td>
      <td valign="middle">
        <a href="https://bloome.im/app?ref=NanmiCoder&utm_medium=github&utm_source=NanmiCoder-MediaCrawler-ivor-202607">Bloome</a> là nền tảng IM cho AI Agent — cho phép nhiều AI agent (Claude, ChatGPT, DeepSeek, v.v.) cùng bạn cộng tác trong một cuộc hội thoại như thành viên trong nhóm, tự động phân công, kiểm tra chéo lẫn nhau, trực tiếp tạo ra bảng tính, tài liệu và bảng điều khiển trực quan. Không cần cấu hình, chạy trên đám mây, dùng được cả trên web lẫn điện thoại, còn có thể chia sẻ agent đã cấu hình cho cả nhóm chỉ với một nhấp. 👉 <a href="https://bloome.im/app?ref=NanmiCoder&utm_medium=github&utm_source=NanmiCoder-MediaCrawler-ivor-202607">Thử Bloome</a>
      </td>
    </tr>
    <tr>
      <td align="center" valign="middle">
        <a href="https://go.nodemaven.com/MediaCrawler"><img src="docs/static/images/nodemaven_logo.svg" width="180" alt="NodeMaven"></a>
      </td>
      <td valign="middle">
        <a href="https://go.nodemaven.com/MediaCrawler">NodeMaven</a> cung cấp dịch vụ proxy chất lượng cao ổn định và đáng tin cậy, phù hợp cho tự động hóa, thu thập dữ liệu web, nghiên cứu SEO và quản lý mạng xã hội. Dịch vụ hỗ trợ độ khả dụng 99.9%, phiên sticky tối đa 7 ngày, sàng lọc chất lượng IP (điểm gian lận của tất cả proxy đều dưới 97%), không cần KYC, và hoàn tối đa 10% lưu lượng. Người dùng MediaCrawler dùng mã ưu đãi <code>CRAWLER35</code> được giảm 35% cho proxy di động và dân cư (residential), dùng <code>CRAWLER40</code> được giảm 40% cho proxy ISP (tĩnh). 👉 <a href="https://go.nodemaven.com/MediaCrawler">Truy cập NodeMaven</a>
      </td>
    </tr>
  </tbody>
</table>

---

## 🤝 Trở thành nhà tài trợ

Trở thành nhà tài trợ, sản phẩm của bạn sẽ được hiển thị tại đây, mỗi ngày nhận được lượng hiển thị lớn!

**Thông tin liên hệ**:
- WeChat: `relakkes`
- Email: `relakkes@gmail.com`
---

## ☕ Mời tác giả một ly cà phê

Nếu dự án này hữu ích với bạn, hoan nghênh ủng hộ tác giả, mỗi sự ủng hộ của bạn đều là động lực để tôi tiếp tục cập nhật ❤️

<table>
<tr>
<td align="center" width="33%">
<img src="docs/static/images/wechat_pay.jpeg" width="250" alt="WeChat"><br>
<b>WeChat</b>
</td>
<td align="center" width="33%">
<img src="docs/static/images/zfb_pay.png" width="250" alt="Alipay"><br>
<b>Alipay</b>
</td>
<td align="center" width="33%">
<a href="https://buymeacoffee.com/relakkes" target="_blank">
<img src="docs/static/images/bmc_button.png" width="250" alt="Buy Me a Coffee">
</a><br>
<b>Buy Me a Coffee</b>
</td>
</tr>
</table>

---

## 📚 Khác
- **Câu hỏi thường gặp**: [Tài liệu đầy đủ MediaCrawler](https://nanmicoder.github.io/MediaCrawler/)
- **Hướng dẫn nhập môn crawler**: [Hướng dẫn miễn phí CrawlerTutorial](https://github.com/NanmiCoder/CrawlerTutorial)
- **Dự án mã nguồn mở crawler tin tức**: [NewsCrawlerCollection](https://github.com/NanmiCoder/NewsCrawlerCollection)


## ⭐ Biểu đồ xu hướng Star

Nếu dự án này hữu ích với bạn, hãy cho một ⭐ Star để ủng hộ, giúp nhiều người biết đến MediaCrawler hơn!

[![Star History Chart](https://api.star-history.com/svg?repos=NanmiCoder/MediaCrawler&type=Date)](https://star-history.com/#NanmiCoder/MediaCrawler&Date)


## 📚 Tham khảo

- **Kho chữ ký Xiaohongshu**: [Kho chữ ký xhs của Cloxl](https://github.com/Cloxl/xhshow)
- **Client Xiaohongshu**: [Kho xhs của ReaJason](https://github.com/ReaJason/xhs)
- **Chuyển tiếp SMS**: [Kho tham khảo SmsForwarder](https://github.com/pppscn/SmsForwarder)
- **Công cụ NAT traversal (internal penetration)**: [Tài liệu chính thức ngrok](https://ngrok.com/docs/)


# Tuyên bố miễn trừ trách nhiệm
<div id="disclaimer"> 

## 1. Mục đích và bản chất của dự án
Dự án này (sau đây gọi là "dự án") được tạo ra như một công cụ nghiên cứu và học tập kỹ thuật, nhằm khám phá và học tập kỹ thuật thu thập dữ liệu mạng. Dự án tập trung vào việc nghiên cứu kỹ thuật crawl dữ liệu trên các nền tảng tự truyền thông, nhằm cung cấp cho người học và nhà nghiên cứu như một công cụ trao đổi kỹ thuật.

## 2. Tuyên bố tuân thủ pháp luật
Nhà phát triển dự án (sau đây gọi là "nhà phát triển") trân trọng nhắc nhở người dùng khi tải xuống, cài đặt và sử dụng dự án này phải tuân thủ nghiêm ngặt các luật và quy định liên quan của nước Cộng hòa Nhân dân Trung Hoa, bao gồm nhưng không giới hạn ở "Luật An ninh mạng của nước Cộng hòa Nhân dân Trung Hoa", "Luật Phản gián của nước Cộng hòa Nhân dân Trung Hoa" và tất cả các luật, chính sách quốc gia áp dụng khác. Người dùng phải tự chịu mọi trách nhiệm pháp lý có thể phát sinh từ việc sử dụng dự án này.

## 3. Giới hạn mục đích sử dụng
Dự án này nghiêm cấm sử dụng cho bất kỳ mục đích bất hợp pháp nào hoặc các hành vi thương mại phi học tập, phi nghiên cứu. Dự án không được dùng cho bất kỳ hình thức xâm nhập bất hợp pháp nào vào hệ thống máy tính của người khác, không được dùng cho bất kỳ hành vi nào xâm phạm quyền sở hữu trí tuệ hoặc các quyền và lợi ích hợp pháp khác của người khác. Người dùng phải đảm bảo rằng mục đích sử dụng dự án này thuần túy là học tập cá nhân và nghiên cứu kỹ thuật, không được dùng cho bất kỳ hình thức hoạt động bất hợp pháp nào.

## 4. Tuyên bố miễn trừ trách nhiệm
Nhà phát triển đã nỗ lực hết sức để đảm bảo tính chính đáng và an toàn của dự án, nhưng không chịu trách nhiệm về bất kỳ tổn thất trực tiếp hoặc gián tiếp dưới bất kỳ hình thức nào có thể phát sinh từ việc người dùng sử dụng dự án này. Bao gồm nhưng không giới hạn ở bất kỳ mất mát dữ liệu, hư hỏng thiết bị, kiện tụng pháp lý nào, v.v. do sử dụng dự án này gây ra.

## 5. Tuyên bố về quyền sở hữu trí tuệ
Quyền sở hữu trí tuệ của dự án này thuộc về nhà phát triển. Dự án này được bảo vệ bởi luật bản quyền và các điều ước bản quyền quốc tế cũng như các luật và điều ước về sở hữu trí tuệ khác. Người dùng có thể tải xuống và sử dụng dự án này với điều kiện tuân thủ tuyên bố này và các luật, quy định liên quan.

## 6. Quyền giải thích cuối cùng
Quyền giải thích cuối cùng về dự án này thuộc về nhà phát triển. Nhà phát triển bảo lưu quyền thay đổi hoặc cập nhật tuyên bố miễn trừ trách nhiệm này bất cứ lúc nào mà không cần thông báo trước.
</div>
