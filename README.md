# baitaplon
<!doctype html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>BTL - Hệ thống Quản lý Thói quen Học tập & Kỷ luật</title>
    <link
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css"
      rel="stylesheet"
    />
    <style>
      body {
        background-color: #f4f6f9;
        font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      }
      .page-section {
        display: none;
      }
      .active-section {
        display: block;
      }
      .jumbotron-custom {
        background: linear-gradient(135deg, #11998e, #38ef7d);
        color: white;
        padding: 3rem 2rem;
        border-radius: 15px;
      }
      .avatar-box {
        width: 100%;
        max-width: 350px;
        margin: 0 auto;
        border: 2px dashed #38ef7d;
        padding: 10px;
        background-color: #fff;
        border-radius: 10px;
      }
      .avatar-box img {
        width: 100%;
        height: auto;
        border-radius: 8px;
        object-fit: cover;
      }
      .card-habit {
        transition: transform 0.2s;
      }
      .card-habit:hover {
        transform: translateY(-5px);
      }

      pre {
        background-color: #272822;
        color: #f8f8f2;
        padding: 15px;
        border-radius: 8px;
        overflow-x: auto;
        font-size: 0.9rem;
      }
    </style>
  </head>
  <body>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark sticky-top shadow">
      <div class="container">
        <a
          class="navbar-brand fw-bold"
          href="#"
          onclick="switchPage('trang-chu')"
          >🎯 SV_KỷLuật</a
        >
        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarNav"
        >
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav ms-auto">
            <li class="nav-item">
              <a
                class="nav-link active"
                id="nav-trang-chu"
                href="#"
                onclick="switchPage('trang-chu')"
                >🏠 Trang Chủ</a
              >
            </li>
            <li class="nav-item">
              <a
                class="nav-link"
                id="nav-quan-ly"
                href="#"
                onclick="switchPage('quan-ly')"
                >📊 Nhật Ký Kỷ Luật</a
              >
            </li>
            <li class="nav-item">
              <a
                class="nav-link"
                id="nav-debug"
                href="#"
                onclick="switchPage('debug')"
                >🛠️ Khu Vực Debug</a
              >
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <div class="container my-4">
      <section id="trang-chu" class="page-section active-section">
        <div class="jumbotron-custom text-center mb-4 shadow-sm">
          <h1 class="display-6 fw-bold">🔥 TRIẾT LÝ KỶ LUẬT BẢN THÂN</h1>
          <p class="fs-5 italic my-3">
            "Kỷ luật không phải là sự gò bó, kỷ luật là tự do. Người không có kỷ
            luật chỉ là nô lệ cho cảm xúc và ham muốn của chính mình."
          </p>
          <div class="mt-2">
            <span class="badge bg-light text-dark p-2 fs-6"
              >🎯 Mục tiêu học kỳ này: Thiết lập chuỗi > 15 ngày kỷ luật</span
            >
          </div>
        </div>

        <div class="row g-4 align-items-center">
          <div class="col-md-5">
            <div class="card p-3 shadow-sm border-0 text-center">
              <h5 class="card-title fw-bold text-secondary mb-3">
                Người Thực Hiện Đề Tài
              </h5>
              <div class="avatar-box mb-3">
                <img
                  src="15e01b2eaa6f2b31727e.jpg"
                  alt="Ảnh kỷ luật cá nhân của Tuấn Minh"
                />
              </div>
              <h5 class="fw-bold text-primary mb-1">Trần Thế Tuấn Minh</h5>
              <p class="text-muted mb-1">Lớp: Quản lý Hệ thống K68</p>
              <p class="text-muted small">Trường: Đại học Công đoàn (DHCD)</p>
            </div>
          </div>

          <div class="col-md-7">
            <h4 class="fw-bold text-secondary mb-3">
              💡 Thói Quen Tốt Cần Tập Trung:
            </h4>
            <div class="vstack gap-3">
              <div
                class="card card-habit border-start border-primary border-4 shadow-sm border-0"
              >
                <div class="card-body py-2">
                  <h6 class="fw-bold text-primary mb-1">
                    🌅 Thức dậy sớm (05:30)
                  </h6>
                  <p class="card-text small text-muted mb-0">
                    Tập thể dục 20 phút và chuẩn bị bài vở trước khi đến giảng
                    đường.
                  </p>
                </div>
              </div>
              <div
                class="card card-habit border-start border-success border-4 shadow-sm border-0"
              >
                <div class="card-body py-2">
                  <h6 class="fw-bold text-success mb-1">
                    📚 Đọc tài liệu chuyên ngành
                  </h6>
                  <p class="card-text small text-muted mb-0">
                    Dành 45 phút mỗi tối tự học nâng cao, đọc trước giáo trình.
                  </p>
                </div>
              </div>
              <div
                class="card card-habit border-start border-warning border-4 shadow-sm border-0"
              >
                <div class="card-body py-2">
                  <h6 class="fw-bold text-warning mb-1">
                    📝 Lập danh sách công việc (To-Do List)
                  </h6>
                  <p class="card-text small text-muted mb-0">
                    Ghi lại 3 việc quan trọng nhất cần hoàn thành trong ngày để
                    không bị trôi bài tập.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="quan-ly" class="page-section">
        <h3 class="mb-4 text-center fw-bold text-success">
          📝 HỆ THỐNG THEO DÕI KỶ LUẬT
        </h3>

        <div class="row g-4">
          <div class="col-lg-4">
            <div
              class="card p-3 shadow-sm border-0 border-top border-success border-4"
            >
              <h5 class="fw-bold text-secondary mb-3">Cập Nhật Tiến Độ</h5>
              <form id="habitForm">
                <div class="mb-3">
                  <label for="studentId" class="form-label small fw-bold"
                    >Mã số sinh viên (Xét chèn bảng):</label
                  >
                  <input
                    type="text"
                    class="form-control"
                    id="studentId"
                    placeholder="Nhập MSSV (Ví dụ: 20230123)"
                    required
                  />
                </div>
                <div class="mb-3">
                  <label for="habitName" class="form-label small fw-bold"
                    >Tên hoạt động / Thói quen:</label
                  >
                  <input
                    type="text"
                    class="form-control"
                    id="habitName"
                    placeholder="Ví dụ: Chạy bộ, Học Code, Đọc sách..."
                    required
                  />
                </div>
                <div class="mb-3">
                  <label for="executionTime" class="form-label small fw-bold"
                    >Khung giờ thực hiện:</label
                  >
                  <input
                    type="text"
                    class="form-control"
                    id="executionTime"
                    placeholder="Ví dụ: 05:30 Sáng hoặc 22:00 Đêm"
                    required
                  />
                </div>
                <div class="mb-3">
                  <label for="durationDays" class="form-label small fw-bold"
                    >Số ngày đã duy trì liên tục:</label
                  >
                  <input
                    type="number"
                    class="form-control"
                    id="durationDays"
                    min="1"
                    placeholder="Nhập số ngày..."
                    required
                  />
                </div>
                <div class="mb-3">
                  <label for="notes" class="form-label small fw-bold"
                    >Nhật ký ngắn / Ghi chú tâm sự:</label
                  >
                  <textarea
                    class="form-control"
                    id="notes"
                    rows="2"
                    placeholder="Hôm nay có mệt không? Mục tiêu là gì?..."
                  ></textarea>
                </div>
                <button type="submit" class="btn btn-success w-100 fw-bold">
                  Ghi Vào Hệ Thống 💾
                </button>
              </form>
            </div>
          </div>

          <div class="col-lg-8">
            <div class="card p-3 shadow-sm border-0">
              <div
                class="d-flex justify-content-between align-items-center border-bottom pb-2 mb-3"
              >
                <h5 class="fw-bold text-secondary m-0">
                  Bảng Theo Dõi Thực Tế
                </h5>
                <span class="badge bg-primary fs-6" id="summaryDays"
                  >Tổng: 0 ngày kỷ luật</span
                >
              </div>

              <div class="table-responsive">
                <table class="table table-hover align-middle" id="habitTable">
                  <thead class="table-dark">
                    <tr>
                      <th>MSSV</th>
                      <th>Thói quen</th>
                      <th>Thời gian</th>
                      <th>Thời lượng</th>
                      <th>Ghi chú sinh viên</th>
                    </tr>
                  </thead>
                  <tbody id="tableBody">
                    <tr id="emptyRow">
                      <td colspan="5" class="text-center text-muted py-4">
                        Chưa có dữ liệu. Vui lòng nhập thông tin ở form bên
                        cạnh!
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="debug" class="page-section">
        <h3 class="mb-4 text-center fw-bold text-danger">
          🛠️ KHU VỰC GỠ LỖI (MÃ NGUỒN)
        </h3>

        <div class="row g-4">
          <div class="col-md-6">
            <div class="card border-0 shadow-sm h-100">
              <div class="card-header bg-danger text-white fw-bold">
                Mã Nguồn Gốc (Đề bài cho)
              </div>
              <div class="card-body">
                <pre><code>function checkEmail(email) {
  if (email.includes("@dhcd.edu.vn") == false) {
    alert("Email không hợp lệ");
  } else {
    console.log("Email đúng định dạng");
  }
}</code></pre>
              </div>
            </div>
          </div>

          <div class="col-md-6">
            <div class="card border-0 shadow-sm h-100">
              <div class="card-header bg-success text-white fw-bold"></div>
              <div class="card-body">
                <pre><code class="text-success">function checkEmail(email) {
  // Phòng hờ trường hợp người dùng bấm hủy hoặc truyền giá trị bậy
  if (!email || typeof email !== 'string') {
    alert("Vui lòng nhập định dạng chuỗi hợp lệ!");
    return false;
  }

  /* * LỖI LOGIC PHÁT HIỆN: 
   * Hàm gốc dùng `.includes()` nên nếu nhập "hack@dhcd.edu.vn.com" 
   * thì hệ thống vẫn báo đúng -> Lỗi bảo mật nghiêm trọng.
   *
   * HƯỚNG KHẮC PHỤC: 
   * Sử dụng `.endsWith()` để ép email phải kết thúc bằng đúng đuôi 
   * của trường Đại học Công đoàn (@dhcd.edu.vn). Đồng thời dùng `.trim()`
   * để xóa bỏ khoảng trắng thừa do người dùng vô tình gõ vào.
   */
  if (email.trim().endsWith("@dhcd.edu.vn") == false) {
    alert("Email sai rồi! Phải sử dụng mail sinh viên trường (@dhcd.edu.vn)");
    return false;
  } else {
    console.log("Xác nhận: Email chính chủ, đúng định dạng trường mình!");
    return true;
  }
}</code></pre>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>

    <div
      class="toast-container position-fixed bottom-0 end-0 p-3"
      style="z-index: 1100"
    >
      <div
        id="disciplineToast"
        class="toast align-items-center text-white bg-dark border-0 shadow-lg"
        role="alert"
        aria-live="assertive"
        aria-atomic="true"
      >
        <div class="d-flex">
          <div class="toast-body fw-bold">
            💪 Kỷ luật tạo nên sức mạnh! Bạn đang làm rất tốt!
          </div>
          <button
            type="button"
            class="btn-close btn-close-white me-2 m-auto"
            data-bs-dismiss="toast"
            aria-label="Close"
          ></button>
        </div>
      </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>

    <script>
      let habitsList = [];

      // Hàm chuyển đổi tab mượt mà
      function switchPage(pageId) {
        const sections = document.querySelectorAll(".page-section");
        sections.forEach((sec) => sec.classList.remove("active-section"));

        document.getElementById(pageId).classList.add("active-section");

        const navLinks = document.querySelectorAll(".nav-link");
        navLinks.forEach((link) => link.classList.remove("active"));
        document.getElementById("nav-" + pageId).classList.add("active");
      }

      document
        .getElementById("habitForm")
        .addEventListener("submit", function (e) {
          e.preventDefault();

          const studentId = document.getElementById("studentId").value.trim();
          const habitName = document.getElementById("habitName").value.trim();
          const executionTime = document
            .getElementById("executionTime")
            .value.trim();
          const durationDays = parseInt(
            document.getElementById("durationDays").value,
          );
          const notes =
            document.getElementById("notes").value.trim() ||
            "Không có ghi chú thêm.";

          const newHabit = {
            studentId: studentId,
            habitName: habitName,
            executionTime: executionTime,
            durationDays: durationDays,
            notes: notes,
          };

          const lastChar = studentId.slice(-1);
          const lastDigit = parseInt(lastChar);

          if (isNaN(lastDigit)) {
            alert("Lỗi: Ký tự cuối cùng của MSSV phải bắt buộc là một chữ số!");
            return;
          }

          if (lastDigit % 2 !== 0) {
            habitsList.unshift(newHabit);
          } else {
            habitsList.push(newHabit);
          }

          renderTable();

          let totalDays = 0;
          let checkToastCondition = false;

          for (let i = 0; i < habitsList.length; i++) {
            totalDays += habitsList[i].durationDays;
            if (habitsList[i].durationDays > 15) {
              checkToastCondition = true;
            }
          }

          document.getElementById("summaryDays").innerText =
            "Tổng: " + totalDays + " ngày kỷ luật";

          if (checkToastCondition) {
            const toastElement = document.getElementById("disciplineToast");
            const showToast = new bootstrap.Toast(toastElement);
            showToast.show();
          }

          document.getElementById("habitForm").reset();
        });

      function renderTable() {
        const tableBody = document.getElementById("tableBody");

        if (habitsList.length === 0) {
          tableBody.innerHTML = `
                    <tr id="emptyRow">
                        <td colspan="5" class="text-center text-muted py-4">Chưa có dữ liệu. Vui lòng nhập thông tin ở form bên cạnh!</td>
                    </tr>`;
          return;
        }

        tableBody.innerHTML = "";

        habitsList.forEach((item) => {
          const rowHTML = `
                    <tr>
                        <td><span class="badge bg-secondary">${item.studentId}</span></td>
                        <td class="fw-bold text-dark">🎯 ${item.habitName}</td>
                        <td>🕒 ${item.executionTime}</td>
                        <td><span class="badge bg-success">${item.durationDays} ngày liên tục</span></td>
                        <td class="text-muted text-truncate" style="max-width: 250px;" title="${item.notes}">${item.notes}</td>
                    </tr>
                `;
          tableBody.innerHTML += rowHTML;
        });
      }
    </script>
  </body>
</html>
