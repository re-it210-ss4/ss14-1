1. Tại sao thiếu hibernate.dialect lại khiến Hibernate không thể khởi động?
   Hibernate là một Framework độc lập với hệ quản trị cơ sở dữ liệu (Database-agnostic). Khi bạn thao tác với Entity trong code Java, Hibernate không biết bên dưới bạn đang dùng MySQL, PostgreSQL hay Oracle.
   Thuộc tính hibernate.dialect đóng vai trò là một "thông dịch viên". Nó báo cho Hibernate biết phải dịch các câu lệnh HQL (Hibernate Query Language) hoặc các thao tác Entity sang đúng ngữ pháp SQL chuẩn của loại Database đó. Nếu không có "thông dịch viên" này, Hibernate sẽ "từ chối hiểu" và ném ra lỗi khởi động.

2. Thuộc tính nào giúp Hibernate tự động tạo bảng từ Java Class?
   Đó chính là thuộc tính hibernate.hbm2ddl.auto (Hibernate to Data Definition Language).
   Khi bạn thiết lập giá trị cho nó (thường là update trong môi trường dev/fresher), Hibernate sẽ quét các class có gắn @Entity, so sánh với Database hiện tại và tự động phát sinh các câu lệnh CREATE TABLE hoặc ALTER TABLE để đồng bộ cấu trúc bảng (như medicines, prescriptions).