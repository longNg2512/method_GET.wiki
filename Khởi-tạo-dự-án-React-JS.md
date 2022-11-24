## Khởi tạo dự án

1. Nhấn tổ hợp `window + r` để mở của sổ `run` sau đó nhập `cmd` để mở `Command Prompt`

![image](https://user-images.githubusercontent.com/117807065/203053479-afcd4a38-9799-4e69-92c6-294bcb4657c9.png)

2. Nhập `npm install create-react-app -g` trong `Command Prompt` hiện lên.

![image](https://user-images.githubusercontent.com/117807065/203053895-d327d0f9-5f58-416d-8c23-564cb37a61ed.png)

3. Sau khi quá trình bên trên hoàn tất, tiếp tục nhập `npm install json-server -g`

![image](https://user-images.githubusercontent.com/117807065/203054323-8c6a5192-ed38-4911-9dcb-c8bfc33dcbc9.png)

4. Tạo một `folder` bằng cách ấn chuột phải vào màn hình `desktop` và đặt tên `folder` mới là `ReactJS`

![image](https://user-images.githubusercontent.com/117807065/203050606-c4186912-1a88-4220-9cfb-51d2ef221350.png)

5. Bên trong folder mới tạo tại thanh địa chỉ gõ `cmd` rồi ấn `Enter` để mở `Command Prompt` trong folder đó.

![image](https://user-images.githubusercontent.com/117807065/203051872-b706a2ae-6447-4638-9d2e-8897554fd4fd.png)

6. Nhập lệnh `create-react-app eledevo-test` và nhấn `Enter`, quá trình tạo mới `React app` sẽ diễn ra.

![image](https://user-images.githubusercontent.com/117807065/203055190-69975371-4e6c-48aa-a573-c0a95e75b969.png)

7. Khi quá trình tạo hoàn thành sẽ có thông báo như sau

![image](https://user-images.githubusercontent.com/117807065/203056196-19dbaca6-d02d-4593-a83f-f7bde2901562.png)

8. Lúc này trong `folder ReactJS` sẽ có một folder tên là `eledevo-test`

![image](https://user-images.githubusercontent.com/117807065/203056331-df3a1cf2-a47a-4025-9fe8-bcfe3f711c0f.png)

9. Tiếp tục vào `folder eledevo-test` mở `Command Prompt`, nhập `npm start` và nhấn `Enter`

![image](https://user-images.githubusercontent.com/117807065/203056835-6637b4e9-4e91-4c24-ab80-18866a3d5d85.png)

10. Các bạn chờ một lát nếu `Command Prompt` hiện thông báo và ở trình duyệt web của bạn có mở lên một tab mới như sau là đã thành công!

![image](https://user-images.githubusercontent.com/117807065/203057671-ba0fc4dc-9387-4e18-bb75-07bfb564ef66.png)

![image](https://user-images.githubusercontent.com/117807065/203058211-b658bae3-c2de-4211-bdfc-c7df9300ba9f.png)


## Cài đặt thư viện
- Ở `folder eledevo_test` mở một cửa sổ `Command Prompt` mới và nhập `npm install redux redux-saga react-redux redux-logger react-router-dom`

![image](https://user-images.githubusercontent.com/117807065/203059427-6c946496-9db5-4ba7-b2fc-c5375743ef47.png)


## Tạo các `folder` và `file` cho dự án

**Lưu ý: Trong Java Script có phân biệt chữ hoa và chữ thường, yêu cầu các bạn nhập chính xác!**
1. Mở dự án bằng `Visual Studio Code` bằng cách nhập mở `Command Prompt` và nhập `code .`. Nếu chưa có `Visual Studio Code` bạn có thể tải về và cài đặt [tại đây!](https://code.visualstudio.com/download).

2. Trong `folder src`, nhấp chuột phải và chọn `New File...` để tạo một `file` mới trong `folder src`

![image](https://user-images.githubusercontent.com/117807065/203062310-13b0f362-4b75-4916-978f-ec75dff0124b.png)

3. Tạo các `file` như sau:

![image](https://user-images.githubusercontent.com/117807065/203066358-beb74041-0f9a-4a0b-abe0-3a1e15ae4b0d.png)

4. Trong `folder src`, nhấp chuột phải và chọn `New Folder...` để tạo một `folder` mới trong `folder src`

![image](https://user-images.githubusercontent.com/117807065/203061312-229d69ee-c31d-41eb-9a90-bcb2e63d74d0.png)

5. Tạo mới các `folder` trong `folder src` như sau:

![image](https://user-images.githubusercontent.com/117807065/203061631-5c4b62bc-c6ee-4826-a150-bfd2af97fabb.png)

6. Tạo mới các `file` trong các `folder` mình vừa tạo như sau:

![image](https://user-images.githubusercontent.com/117807065/203063244-f80528b0-c64c-457d-8ac9-0f4c72da9742.png)

7. Vào file `index.js` trong `folder src` nhập đoạn code sau: 

![image](https://user-images.githubusercontent.com/117807065/203064035-9493724b-ba9d-4378-b6b5-da904f79e719.png)

8. File constants.js

![image](https://user-images.githubusercontent.com/117807065/203065623-ff2e3527-b721-42cd-befe-22ccc325cfd6.png)

9. File dataAction.js

![image](https://user-images.githubusercontent.com/117807065/203073860-23d798c5-3598-4627-97a2-3fd4664f6dad.png)

10. File DataComponent.js

![image](https://user-images.githubusercontent.com/117807065/203074142-eefd6ad1-0c66-43d6-a6f3-9fb281320bc6.png)

11. File Data Container.js

![image](https://user-images.githubusercontent.com/117807065/203074480-3393a65d-9515-457c-b9d7-191ad3283b38.png)

12. File fetchAPI.js

![image](https://user-images.githubusercontent.com/117807065/203074589-b5680d6e-45c2-409c-a47f-185d652b55a8.png)

13. File dataSaga.js

![image](https://user-images.githubusercontent.com/117807065/203078648-69b9e341-3017-4622-b2d1-0787742fccf2.png)

14. File index.js (Saga)

![image](https://user-images.githubusercontent.com/117807065/203078752-bd3e018e-d43c-48e2-be0b-0588ec470e42.png)

15. File dataReducer.js

![image](https://user-images.githubusercontent.com/117807065/203079084-d25a0fdb-91d2-4293-a288-7222e16693a7.png)

![image](https://user-images.githubusercontent.com/117807065/203079145-830600be-7437-4e3e-bf4c-805d4aa25a19.png)

16. File index.js (Reducer)

![image](https://user-images.githubusercontent.com/117807065/203079264-65813746-dec0-4e2c-8519-267be10d0557.png)

17. File db.json

![image](https://user-images.githubusercontent.com/117807065/203079391-49873d10-bf91-4b77-851b-67a602f4562f.png)

18. File Router.js

![image](https://user-images.githubusercontent.com/117807065/203079637-3903dea3-a4cb-4e6a-a2c6-e20084983344.png)

19. File Home.js

![image](https://user-images.githubusercontent.com/117807065/203079772-aad6a894-ae8d-40ae-89c9-4f83c06b35b4.png)

20. File DataPage.js

![image](https://user-images.githubusercontent.com/117807065/203079884-c91d4652-4c0c-4c39-9aaf-971f556ba01a.png)

21. File index.js (Pages)

![image](https://user-images.githubusercontent.com/117807065/203079984-fa5ddcbf-90ca-45de-9862-1fdd0cf77b35.png)

22. File App.js

![image](https://user-images.githubusercontent.com/117807065/203701291-7c959887-d24a-4078-aa43-0fef3818083f.png)


## Chạy dự án
1. Vào `folder eledevo_test` mở `Command Prompt` nhập `npm start` rồi nhấn `Enter`
2. Để chạy `db.json`, vào folder src trong `folder eledevo_test`, mở `Command Prompt` nhập `json-server -p 3001 db.json`

![image](https://user-images.githubusercontent.com/117807065/203081334-024b2431-06c2-43d7-aea0-da6ef59998ae.png)


3. Nếu trong trình duyệt web hiện ra như thế này thì chúc mừng bạn 🎉🎉🎉

![image](https://user-images.githubusercontent.com/117807065/203081165-cc29c091-26a0-476f-b0f1-8232d0fb8942.png)

![image](https://user-images.githubusercontent.com/117807065/203081503-2771bdee-7237-4d06-b50d-f7d80b8a2b1c.png)

