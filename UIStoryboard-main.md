# UIStoryboard+main

Расширение Storyboard для простого инициирования с разделением по платформе iPad / iPhone.

`var main` - main storyboard объект по умолчанию. Берёт имя описанное в info по ключу "UIMainStoryboardFile". Если по указанному ключу значение отсутсвует, будет использовано имя "Main"

`class func storyboard(name: String) -> UIStoryboard` - Классовый метод для получения storyboard по имени файла.
Он возвращает storyboard согласно следующим правилам:
- Если существует storyboard с name, то он считается универсальным и возвращается
- Если storyboard с name отсутсвует, то к имени добавляется postfix соответствующий текущей платформе
"_iPad" / "_iPhone" после чего инициируется по обычным правилам

`convenience init(name: String)` - Инициализатор использующий Bundle.main в качестве второго параметра
