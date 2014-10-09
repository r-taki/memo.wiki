拍子抜けするレベルで簡単

# インストール
Gemfileに```gem 'fullcalendar-rails'```入れて```bundle install```

# 設定
jsとcssに```require fullcalendar```追加

# 設置

```js calendar.js
$(document).ready(function() {
    $('#calendar').fullCalendar({
    })
});
```