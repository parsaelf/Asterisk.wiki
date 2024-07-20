

## **دریافت لاگ‌ها**

### **Endpoint: `/get_logs`**
### **Type: POST**

این Endpoint انواع مختلفی از لاگ‌ها را دریافت می‌کند:

1. **لاگ سیستم‌های متصل به SIP**
2. **لاگ سیستم‌های قطع شده از SIP**
3. **لاگ سیستم‌های حذف شده از SIP**
4. **لاگ تماس‌ها**
5. **لاگ مختصر تماس‌های زنده**
6. **لاگ خطاها و هشدارها**
7. **لاگ کانال‌ها**
8. **لاگ جزئیات تماس‌ها**

### پارامترها و پاسخ‌ها

1. **اتصال‌ها (Connections)**
    - **Args**: `{"type":"Connections"}`
    - **Response**:
    ```json
    [
      {
        "Domain": "200@192.168.43.121:64961",
        "Id-Hash": "None",
        "TimeExpiration": "3600",
        "TypePort": "tcp",
        "channel": "200",
        "type": "Added"
      },
      {
        "Domain": "200@192.168.43.121:64995",
        "Id-Hash": "None",
        "TimeExpiration": "3600",
        "TypePort": "tcp",
        "channel": "200",
        "type": "Added"
      },
      {
        "Domain": "100@192.168.43.121:61292",
        "Id-Hash": "847dc9c0d024300d",
        "TimeExpiration": "600",
        "TypePort": "tcp",
        "channel": "100",
        "type": "Added"
      },
      {
        "Domain": "100@192.168.43.121:64996",
        "Id-Hash": "f0f1e155e4cdb7ae",
        "TimeExpiration": "600",
        "TypePort": "TCP",
        "channel": "100",
        "type": "Added"
      }
    ]
    ```

2. **قطع اتصال‌ها (ConKill)**
    - **Args**: `{"type":"ConKill"}`
    - **Response**:
    [
      ```json
      {
        "Domain": "200@192.168.43.121:64716",
        "Id-Hash": "None",
        "TypePort": "tcp",
        "channel": "200",
        "type": "Removed"
      },
      {
        ```json
      {
        "Domain": "100@192.168.43.121:64711",
        "Id-Hash": "17dd82cea40be727",
        "TypePort": "TCP",
        "channel": "100",
        "type": "Removed"
      },
      {
        "Domain": "100@192.168.43.121:61292",
        "Id-Hash": "847dc9c0d024300d",
        "TypePort": "tcp",
        "channel": "100",
        "type": "Removed"
      }
    ]
    ```

3. **حذف اتصال‌ها (ConRm)**
    - **Args**: `{"type":"ConRm"}`
    - **Response**:
    ```json
    [
      {
        "Domain": "200@192.168.43.121:64716",
        "Id-Hash": "None",
        "TypePort": "tcp",
        "channel": "200",
        "type": "Deleted"
      },
      {
        "Domain": "100@192.168.43.121:64711",
        "Id-Hash": "17dd82cea40be727",
        "TypePort": "TCP",
        "channel": "100",
        "type": "Deleted"
      },
      {
        "Domain": "100@192.168.43.121:61292",
        "Id-Hash": "847dc9c0d024300d",
        "TypePort": "tcp",
        "channel": "100",
        "type": "Deleted"
      }
    ]
    ```

4. **جزئیات تماس‌ها (DetailCalls)**
    - **Args**: `{"type":"DetailCalls"}`
    - **Response**:
    ```json
    [
      {
        "Action": "1",
        "CallAction": "Dial",
        "Dialplan": "internal",
        "channel": "100",
        "origin&aim": "PJSIP/200-00000000\", PJSIP/100\"",
        "type": "Executing"
      }
    ]
    ```

5. **لاگ تماس‌ها (LogCalls)**
    - **Args**: `{"type":"LogCalls"}`
    - **Response**:
    ```json
    [
      {
        "CallToChannel": "PJSIP/100",
        "type": "Called"
      }
    ]
    ```

6. **خطاها و هشدارها (ERROR)**
    - **Args**: `{"type":"ERROR"}`
    - **Response**:
    ```json
    [
      {
        "type": "",
        "Error": "",
        "Time": ""
      }
    ]
    ```

7. **کانال‌ها (Channels)**
    - **Args**: `{"type":"Channels"}`
    - **Response**:
    ```json
    {
      "ActiveChanel": {
        "Count": "2",
        "ListChanel": "[{'chanel': '100', 'Max_Connections': '15'}, {'chanel': '200', 'Max_Connections': '20'}]"
      },
      "DeactiveChanel": {
        "Count": "4",
        "ListChanel": "[{'chanel': '155', 'Max_Connections': '5'}, {'chanel': '180', 'Max_Connections': '5'}, {'chanel': '356', 'Max_Connections': '6'}, {'chanel': '555', 'Max_Connections': '6'}]"
      }
    }
    ```

8. **طرح تماس‌ها (Dialplan)**
    - **Args**: `{"type":"Dialplan"}`
    - **Response**:
    ```json
    {
      "ListDialplan": [
        "internal",
        "dundi-e164-canonical",
        "dundi-e164-customers",
        "dundi-e164-via-pstn",
        "dundi-e164-local",
        "dundi-e164-switch"
      ]
    }
    ```

9. **تماس‌های مستقیم (DTC)**
    - **Args**: `{"type":"DTC"}`
    - **Response**:
    *حجم پاسخ بیش از 20 کیلوبایت است*
    ```json
    [
      {
        "CallerId": "\"\" <100>",
        "Dial": "CallTo(PJSIP/200)",
        "Status": "NO ANSWER",
        "TimeAnswer": "",
        "TimeEnd": "2024-06-28 13:16:28",
        "TimeStart": "2024-06-28 13:16:24",
        "destination": "200",
        "destination_channel": "PJSIP/200-00000001",
        "dialplan": "internal",
        "origin": "100",
        "origin_channel": "PJSIP/100-00000000"
      },
      {
        "CallerId": "\"sip200\" <200>",
        "Dial": "CallTo(PJSIP/100)",
        "Status": "ANSWERED",
        "TimeAnswer": "2024-06-28 13:16:57",
        "TimeEnd": "2024-06-28 13:17:18",
        "TimeStart": "2024-06-28 13:16:52",
        "destination": "100",
        "destination_channel": "PJSIP/100-00000003",
        "dialplan": "internal",
        "origin": "200",
        "origin_channel": "PJSIP/200-00000002"
      }
    ]
    ```

### پاسخ بدون داده
در صورتی که داده‌ای وجود نداشته باشد، پاسخ به شکل زیر خواهد بود:
```json
{
  "Message": "data does not exist",
  "Status": "Denied"
}
```

---

## دریافت اطلاعات Dialplan

### Endpoint: `/detail_dialplan`
### Type: POST
### Args: `{"type": "name"}`

به جای مقدار `name` برای پارامتر `type` باید اسم Dialplan مدنظر خود را بنویسید.

**مثال پاسخ برای درخواست:**
- **Args**: `{"type": "internal"}`
- **Response**:
```json
{
  "Channel": [
    "100",
    "155",
    "180",
    "200"
  ],
  "CreateBy": "pbx_config",
  "Detail": {
    "100": "Dial(phone/100)",
    "155": "Reject()",
    "180": "Dial(phone/180)",
    "200": "Sound(tt-allbusy)"
  }
}
```
اگر Dialplan وارد شده در لیست وجود نداشته باشد:
```json
{
  "Message": "Dialplan does not exist",
  "Status": "Denied"
}
```

---

برای ساخت کانال (شماره) در سیستم شما، می‌توانید از Endpoint و پارامترهای زیر استفاده کنید:

### Endpoint: `/create`
### Type: POST

### آرگومان‌ها:
```json
{
  "type": "channel",
  "dialplan": "",
  "password": "",
  "username": "",
  "Detail": "True",
  "Connections": 5,
  "part": ""
}
```

### توضیحات پارامترها:

- `type` (string): برای مشخص کردن نوع درخواست که می‌تواند `channel` یا `dialplan` باشد.
- `dialplan` (string): باید از لیست Dialplan‌های موجود انتخاب شود.
- `password` (int): مقدار عددی که به عنوان رمز عبور استفاده می‌شود.
- `username` (int): مقدار عددی که به عنوان نام کاربری استفاده می‌شود.
- `Detail` (boolean): اگر مقدار `True` باشد، پارامترهای `Connections` و `part` نیز باید مقدار دهی شوند.
- `Connections` (int): تعداد محدودیت اتصال کاربران به کانال (شماره) که در صورت وارد نشدن این پارامتر یا اگر مقدار `Detail` برابر با `False` باشد، مقدار پیش‌فرض 1 خواهد بود.
- `part` (string): می‌تواند یکی از مقادیر زیر باشد:
  - `Dial`: به معنای اتصال تماس.
  - `Sound`: به معنای اتصال تماس به یک صدای ضبط شده.
  - `Reject`: به معنای قطع تماس.
  
  اگر `part` برابر با `Sound` باشد، باید پارامتر `music` نیز ارسال شود که مقدار آن فعلاً باید `tt-allbusy` باشد.

### مثال‌های پاسخ:

**پاسخ موفق:**
```json
{
  "ChanelLists": {
    "ActiveChanel": {
      "Count": "2",
      "ListChanel": "[{'chanel': '100', 'Max_Connections': '15'}, {'chanel': '200', 'Max_Connections': '20'}]"
    },
    "DeactiveChanel": {
      "Count": "5",
      "ListChanel": "[{'chanel': '155', 'Max_Connections': '5'}, {'chanel': '180', 'Max_Connections': '5'}, {'chanel': '356', 'Max_Connections': '6'}, {'chanel': '555', 'Max_Connections': '6'}, {'chanel': '580', 'Max_Connections': '1'}]"
    }
  },
  "Message": "Successfully",
  "Status": "Successfully"
}
```

**پاسخ رد شده:**
```json
{
  "ChanelLists": {
    "ActiveChanel": {
      "Count": "2",
      "ListChanel": "[{'chanel': '100', 'Max_Connections': '15'}, {'chanel': '200', 'Max_Connections': '20'}]"
    },
    "DeactiveChanel": {
      "Count": "5",
      "ListChanel": "[{'chanel': '155', 'Max_Connections': '5'}, {'chanel': '180', 'Max_Connections': '5'}, {'chanel': '356', 'Max_Connections': '6'}, {'chanel': '555', 'Max_Connections': '6'}, {'chanel': '580', 'Max_Connections': '1'}]"
    }
  },
  "Message": "request rejected by asterisk",
  "Status": "Denied"
}
```

**پاسخ پارامتر اشتباه:**
```json
{
  "Message": "username not int",
  "Status": "Denied"
}
```

### پارامترهای اجباری:

- `type` (string)
- `dialplan` (string)
- `password` (int)
- `username` (int)
- `Detail` (boolean)

### پارامترهای اجباری در صورت `Detail = True`:

- `Connections` (int)
- `part` (string)

### پارامترهای اجباری در صورت `part = Sound`:

- `music` (string)

با استفاده از این راهنما می‌توانید به‌درستی کانال (شماره) جدیدی ایجاد کنید و در صورت نیاز به جزئیات بیشتر، سوال خود را مطرح کنید.