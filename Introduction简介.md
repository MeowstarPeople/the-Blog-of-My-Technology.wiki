**# Goals目标**
### 我们的目标就是使得Android应用的编写和维护更加容易。
### 我们坚信，简洁的代码加上清晰的意图，是达成这些目标的最好方法。
### Robert C. Martin这样写道：阅读代码的时间和写代码的时间比率超过10:1，因此易读的代码使得写更简单。当我们享受开发Android程序时，经常会想到：为什么我们总是重复地写着相同的代码？为什么我们的app越来越难以维护？ Context和 Activity 是神奇的对象，特别是和threads混杂在一起后将会更加复杂，很难去暴露API，大量的匿名监听类和不必要的强制转换……我们不能改进这些状况吗？
**# 如何改进？**
### 使用Java注解，开发者可以指示他们的意图，并让Androidannotations在编译时生成样板代码。
**## 下一步**
### Convinced? [Get started!](https://github.com/excilys/androidannotations/wiki/Configuration)
### Curious? [Read how it works](https://github.com/excilys/androidannotations/wiki/HowItWorks)
### Need proofs? [See the apps already using AndroidAnnotations](https://github.com/excilys/androidannotations/wiki/Apps-using-AndroidAnnotations)
### Looking for recipes? [Read the cookbook](https://github.com/excilys/androidannotations/wiki/Cookbook)
**# 示例代码**
`@EActivity(R.layout.translate) // Sets content view to R.layout.translate`
`public class TranslateActivity extends Activity {`

    `@ViewById // Injects R.id.textInput`
    `EditText textInput;`

    `@ViewById(R.id.myTextView) // Injects R.id.myTextView`
    `TextView result;`

    `@AnimationRes // Injects android.R.anim.fade_in`
    `Animation fadeIn;`

    `@Click // When R.id.doTranslate button is clicked `
    `void doTranslate() {`
         `translateInBackground(textInput.getText().toString());`
    `}`

    `@Background // Executed in a background thread`
    `void translateInBackground(String textToTranslate) {`
         `String translatedText = callGoogleTranslate(textToTranslate);`
         `showResult(translatedText);`
    `}`
   
    `@UiThread // Executed in the ui thread`
    `void showResult(String translatedText) {`
         `result.setText(translatedText);`
         `result.startAnimation(fadeIn);`
    `}`

    `// [...]`
`}`