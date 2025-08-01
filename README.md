#include <iostream>
#ifdef _WIN32
  #include <winsock2.h>
  #pragma comment(lib, "ws2_32.lib")
  typedef int socklen_t;
#else
  #include <sys/types.h>
  #include <sys/socket.h>
  #include <netinet/in.h>
  #include <unistd.h>
#endif

const char* http_response =
"HTTP/1.1 200 OK\r\n"
"Content-Type: text/html; charset=UTF-8\r\n\r\n"
"<!DOCTYPE html>"
"<html lang=\"fa\">"
"<head><meta charset=\"UTF-8\"><title>cartonhub</title></head>"
"<body style=\"background-color:#000; color:#fff; font-family:sans-serif;\">"
"<h1>سلام! این سایت cartonhub ساخته شده با C++</h1>"
"<p>نمونه ساده وب‌سرور</p>"
"</body></html>";

int main() {
#ifdef _WIN32
    WSADATA wsaData;
    WSAStartup(MAKEWORD(2,2), &wsaData);
#endif

    int server_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (server_fd == -1) {
        std::cerr << "خطا در ایجاد سوکت\n";
        return 1;
    }

    sockaddr_in addr;
    addr.sin_family = AF_INET;
    addr.sin_port = htons(8080);
    addr.sin_addr.s_addr = INADDR_ANY;

    if (bind(server_fd, (sockaddr*)&addr, sizeof(addr)) < 0) {
        std::cerr << "خطا در bind کردن\n";
        return 1;
    }

    if (listen(server_fd, 10) < 0) {
        std::cerr << "خطا در listen\n";
        return 1;
    }

    std::cout << "سرور روی پورت 8080 اجرا شد. مرورگر رو باز کن و به http://localhost:8080 برو\n";

    while (true) {
        sockaddr_in client_addr;
        socklen_t client_len = sizeof(client_addr);
        int client_fd = accept(server_fd, (sockaddr*)&client_addr, &client_len);
        if (client_fd < 0) {
            std::cerr << "خطا در accept\n";
            continue;
        }

        send(client_fd, http_response, strlen(http_response), 0);
#ifdef _WIN32
        closesocket(client_fd);
#else
        close(client_fd);
#endif
    }

#ifdef _WIN32
    WSACleanup();
#endif
    return 0;
}      color: #ff9900;
      margin-bottom: 10px;
      font-weight: 700;
    }

    .cards {
      display: flex;
      flex-wrap: wrap;
      gap: 15px;
    }

    .card {
      background-color: #111;
      border-radius: 8px;
      width: 200px;
      overflow: hidden;
      cursor: pointer;
      transition: transform 0.2s;
    }

    .card:hover {
      transform: scale(1.05);
    }

    .card img {
      width: 100%;
      height: 120px;
      object-fit: cover;
    }

    .card .title {
      padding: 10px;
      font-size: 16px;
      color: #fff;
    }

    footer {
      background-color: #1c1c1c;
      text-align: center;
      padding: 20px;
      color: #777;
      font-size: 13px;
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">
      <span class="brand-part1">carton</span><span class="brand-part2">hub</span>
    </div>
    <nav>
      <ul>
        <li>Home</li>
        <li>Categories</li>
        <li>Popular</li>
        <li>New</li>
      </ul>
    </nav>
    <div class="search-box">
      <input type="text" placeholder="Search cartoons...">
    </div>
  </header>

  <main>
    <section class="category">
      <h2>Suggested Cartoons</h2>
      <div class="cards">
        <div class="card">
          <img src="https
