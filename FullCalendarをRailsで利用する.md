拍子抜けするレベルで簡単

# インストール
Gemfileに```gem 'fullcalendar-rails'```入れて```bundle install```

# 設定
jsとcssに```require fullcalendar```追加

# 設置
calendar.js作って
```js
$(document).ready(function() {
    $('#calendar').fullCalendar({
    })
});
```

配置したい場所に
```html
<div id="calendar"></div>
```

これだけ