## Presentation 
### Namespace (NTW.Presentation)
Статический класс позволяющий определить для каких типов следует создать Ui.
Содержит два метода:
* Generation(Func<Type, bool> TypesCondition, Func<Type, bool> EnumCondition) - создает шаблоны данных для типов удовлетворяющих условие TypesCondition
* Generation(Func<Type, bool> TypesCondition) - создает провайдеры данных для enum типов