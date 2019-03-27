# Шаблонные классы
1) Определение шаблона класса. - [simpleTemplate.h](https://github.com/Vipon/CPP_lessons/blob/master/8_Lesson/simpleTemplate/simpleTemplate.h), [simpleTemplateTest.cpp](https://github.com/Vipon/CPP_lessons/blob/master/8_Lesson/simpleTemplate/simpleTemplateTest.cpp)
2) Нетипизированные аргументы - аргументы-выражения. Нельзя изменять подобные аргументы или получить их адресс. - [nonTypeTemplate.h](https://github.com/Vipon/CPP_lessons/blob/master/8_Lesson/nonTypeTemplate/nonTypeTemplate.h), [nonTypeTemplateTest.cpp](https://github.com/Vipon/CPP_lessons/blob/master/8_Lesson/nonTypeTemplate/nonTypeTemplateTest.cpp) 
   * Целочисленные типы.
   * Перечисления (enum).
   * Ссылки и указатели.
   * Нельзя использовать типы с плавающей запятой (float, double)! Исторические проблемы с плавучкой.
3) Рекурсивное использование шаблонов. - [recursiveTemplate.h](https://github.com/Vipon/CPP_lessons/blob/master/8_Lesson/recursiveTemplate/recursiveTemplate.h), [recursiveTemplateTest.cpp](https://github.com/Vipon/CPP_lessons/blob/master/8_Lesson/recursiveTemplate/recursiveTemplateTest.cpp)
4) Использование нескольких параметров типа.
5) Параметры типа по умолчанию в шаблонах. - [stack.h](https://github.com/Vipon/CPP_lessons/blob/master/8_Lesson/stack/stack.h), [stackTest.cpp](https://github.com/Vipon/CPP_lessons/blob/master/8_Lesson/stack/stackTest.cpp)
   * template<class T = int> (можно использовать в шаблонах класса, нельзя в функциях (исторически)).
   * template<int val = 0> (и там и там можно использовать).
6) Специализация шаблона. - [explicitStackTest.cpp](https://github.com/Vipon/CPP_lessons/blob/master/8_Lesson/explicitStack/explicitStackTest.cpp)
   * Неявное создание экземпляра **vector<double> arr;**.
   * Явное создание экземпляра **template class vector<double>;**.
   * Явная специализация шаблона класса. template <> class ClassName<TypeName> {}.
   * Частичная специализация template <template T> class ClassName<T, TypeName> {}.
     * Угловые скобочки содержат список ещё не специализированных типов. Если у компилятора есть несколько подходящих шаблонов, то он выберет наиболее специализированный.
7) Шаблоные члены классов.
8) Шаблоны, как параметры.
9) Шаблонные классы и друзья.
   * Нешаблонные друзья.
   * Шаблонные друзья - связанные и несвязанные.
10) Псевдоними для шаблонов.
   * typedef std::array<double, 42> dArray;
   * Создание семества псевдонимов C++11 
```
template<int num>
    using dArray = std::array<double, num>
```

   