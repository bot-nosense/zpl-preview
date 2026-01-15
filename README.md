# Project ZPL

## Giải quyết vấn đề
Preview, in tem và xuất tệp PDF cho tệp ZPL.

## Tổng quan giải pháp
1. Xử lý theo mô hình tách lớp:   
- Sử dụng: Winform App C# NET 4.8  
- UI chỉ hiển thị và điều phối  
- Logic nghiệp vụ tập trung ở lớp Common/Service.  
2. Preview ZPL qua API, in RAW, và xuất PDF với độ nét cao.  
3. Các luồng nặng chạy bất đồng bộ, có cơ chế hủy và gom lỗi tập trung (network, rate-limit, payload lớn).  

## Thành quả (demo / output)
- Demo: [demo/](demo/)
- Screenshot: [screenshots/](screenshots/)
- Sample output: [samples/](samples/)

## Source code
Core source code được giữ private.  
Repo này dùng để showcase tư duy thiết kế và kết quả thực tế.    

# Structure

    Project                         
    ├─ demo/                                 
    │    └─ video.mp4  
    ├─ samples/                        
    │    └─ sample-iutput.txt  
    ├─ screenshots/                           
    │    ├─ result-output.png                           
    │    └─ ui.png      
    └─ README.md                     
