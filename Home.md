Добро пожаловать на NTW.Presentation wiki!

Вкратце опишу как использовать.

В первую очередь создаем приложение типа Wpf (Framework 4.0)

Добавим класс наследованный от NTW.Presentation:

`public class MyPresentation : Presentation
 {}`

Далее определяем нужные свойства:
`public class MyPresentation : Presentation
 {
     public string Name { get; set; }

     public int Value { get; set; }
 }`

//дописать