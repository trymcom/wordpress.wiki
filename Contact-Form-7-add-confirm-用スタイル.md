```css
/* 確認画面
--------------------------------------------------------- */
select.wpcf7c-conf {
  border: none;
  background: none;

  -webkit-appearance: none;
     -moz-appearance: none;
          appearance: none;
}

input[type="email"],
input[type="tel"],
input[type="text"],
input[type="password"],
textarea {
  &.wpcf7c-conf {
    border: none;
    background: transparent;
  }
}

input:-webkit-autofill {
  -webkit-box-shadow: 0 0 0 1000px #fff inset;
  &.wpcf7c-conf {
    -webkit-box-shadow: 0 0 0 1000px #f2f2f2 inset;
  }
}

.wpcf7-mail-sent-ok {
  display: none;
}
```