## Initial Project Creation

1. Select Launcher perspective
2. Select WSTK debug adapter
3. Select Overview Tab
4. Ensure Simplicity SDK 2024.6.1 is selected

![image](https://github.com/user-attachments/assets/e3297885-003d-4235-9186-e771a1230f59)

5. Select Example Projects & Demos
6. Search for "empty"
7. Create "Bluetooth - SoC Empty" project

![image](https://github.com/user-attachments/assets/b8ece81f-1e80-4a69-b6f0-b9c6c1a468a5)

8. Optionally change project name
9. Click "Finish"

![image](https://github.com/user-attachments/assets/d37637d1-7670-40a4-91ae-efd71e386707)

## GATT Configuration

10. Select "gatt_configuration.bgconf" file
11. Click left most icon (
![image](https://github.com/user-attachments/assets/f1a29302-afb4-4841-a34f-8748aa09de81)
)
12. Select "New Service" from menu

![image](https://github.com/user-attachments/assets/edcf44c2-63d3-46fd-9316-231c6685574a)

13. Select the newly created service
14. Optionally change the name.  This field is informational only, it does not affect generated code.

![image](https://github.com/user-attachments/assets/a19fb730-6bb6-44d9-9d86-7bb95099f576)

15. Click left most icon again (with new service selected)
16. This time select "New Characteristic"

![image](https://github.com/user-attachments/assets/a10cbc0d-b572-4538-9ee0-b0a1f392166a)

17 Expand the selected service and select the new characteristic
18. Optionally rename the characteristic.  Again, this is informational.

![image](https://github.com/user-attachments/assets/9a40c069-112b-41f5-b80f-bd74f658ce5f)

19. There is no step 19.
20. Click ID check box and enter "address".  This is relevant.  The code refers to this label.
21. Select "USER" characteristic type.
22. Enable "Write" property.

![image](https://github.com/user-attachments/assets/3a9797d5-cf39-4a75-a474-776e965571cf)

23. Select the "Device Name" characteristic in the "Generic Access" service.
24. Set a unique name for your device so you can recognize it.
25. Unselect and then select the Value Length checkbox.  This will automatically set the length correctly.

![image](https://github.com/user-attachments/assets/a48641ce-e117-45ea-8504-c6d002f5fcbc)

## Software Components

26. Select the .slcp file
27. Select Software Components tab
28. Search for "periodic"
29. Right click pane with Bluetooth

![image](https://github.com/user-attachments/assets/7a9198a7-f2f7-4a5e-b787-6870cc0f24c7)

30. Select ""
31. Click "Install"

![image](https://github.com/user-attachments/assets/a7d4a563-9e3f-42a9-805f-7599d49ef072)

32. Select ""
33. Click Install

![image](https://github.com/user-attachments/assets/438fc87b-d9b5-471a-b91c-80f130e0b508)
