Первое, что нужно сделать — создать проект. Для этого нажимаем правой кнопкой на решении *ThinkingHome* или директории *Plugins* и выбираем пункт *Add->New Project*.

[![Проект плагина](https://habrastorage.org/files/5bf/364/5a1/5bf3645a1f084823b54011c49481e491.png)](https://habrastorage.org/files/5bf/364/5a1/5bf3645a1f084823b54011c49481e491.png)


Любой плагин представляет собой библиотеку классов C#. Решения именуются следующим образом: `ThinkingHome.Plugins.PluginName`, где «`PluginName`» - название разрабатываемого плагина. Названия плагинов должны быть уникальными, причём называть правильно лучше сразу, так как переименование решения плагина не изменит имени его директории.

Название плагина на скриншоте ниже — «`NooAPI`».
[![Название проекта](https://habrastorage.org/files/630/e6c/a98/630e6ca984c44d528be6ca159ee26ff7.png)](https://habrastorage.org/files/630/e6c/a98/630e6ca984c44d528be6ca159ee26ff7.png)


Основной класс решения должен быть назван `PluginNamePlugin.cs`, здесь это `NooAPIPlugin.cs`. Можно переименовать стандартный класс.
[![Переименование стандартного файла класса](https://habrastorage.org/files/66d/379/c32/66d379c32b06412295f929209c3477f2.png)](https://habrastorage.org/files/66d/379/c32/66d379c32b06412295f929209c3477f2.png)


Далее нужно заменить `AssemblyInfo` плагина на `AssemblyInfo` проекта, для этого нужно удалить файл `AssemblyInfo.cs` из решения проекта и перетащить ссылку на него из любого проекта плагина в репозитории. Путь в свойствах файла должен указывать на AssemblyInfo в корне проекта.

[![Замена AssemblyInfo](https://habrastorage.org/files/9ba/f18/b32/9baf18b324c0463aa9c7f952d9a08e13.png)](https://habrastorage.org/files/9ba/f18/b32/9baf18b324c0463aa9c7f952d9a08e13.png)
[![Замена AssemblyInfo](https://habrastorage.org/files/20b/41f/4fc/20b41f4fc21d4762bfa125d84d32343c.png)](https://habrastorage.org/files/20b/41f/4fc/20b41f4fc21d4762bfa125d84d32343c.png)

Для проекта нужно добавить ссылки на библиотеку `System.ComponentModel.Composition`.
[![Добавление зависимостей](https://habrastorage.org/files/9ce/39d/b80/9ce39db801d541c2a4f4cb68e7cd86cf.png)](https://habrastorage.org/files/9ce/39d/b80/9ce39db801d541c2a4f4cb68e7cd86cf.png)
[![Добавление System.ComponentModel.Composition](https://habrastorage.org/files/b29/1cd/b85/b291cdb85e1b47dd9a26e9009c9fe8e3.png)](https://habrastorage.org/files/b29/1cd/b85/b291cdb85e1b47dd9a26e9009c9fe8e3.png)

И ссылку на библиотеку ThinkingHome.Core.Plugins, в которой содержатся базовые классы для плагинов. Зависимости от других плагинов подключаются аналогичным образом.
[![Добавление ThinkingHome.Core.Plugins](https://habrastorage.org/files/46a/7cf/db8/46a7cfdb86b44cf9b97815fef777516e.png)](https://habrastorage.org/files/46a/7cf/db8/46a7cfdb86b44cf9b97815fef777516e.png)

После этого нужно пометить класс плагина атрибутом `[Plugin]` и унаследовать его от базового плагина «`PluginBase`». Для заполнения списка используемых библиотек воспльзуемся автоматическим подключением необходимых библиотек *C#*
[![Наследование](https://habrastorage.org/files/4a6/d00/57b/4a6d0057b5d245258214a9b40c973a2c.png)](https://habrastorage.org/files/4a6/d00/57b/4a6d0057b5d245258214a9b40c973a2c.png)

Для предотвращения конфликтов при сборке плагина нужно отключить копирование сторонних библиотек при сборке параметром `CopyLocal = False`. Библиотекам, подключаемым только для этого плагина нужно, наоборот, нужно разрешить копирование в директорию сборки.
[![Установка CopyLocal](https://habrastorage.org/files/aca/e5b/c49/acae5bc49a0b4585b846d00e5a6e07c0.png)](https://habrastorage.org/files/aca/e5b/c49/acae5bc49a0b4585b846d00e5a6e07c0.png)

В нашем проекте все плагины собираются в директорию `\build\Debug(Release)\ThinkingHome.PluginName`, и для соответствия правилам проекта нужно изменить путь сборки следующим образом как для режима Debug, так и для режима Release.
[![Build Path](https://habrastorage.org/files/399/207/5f0/3992075f0b7f4743b5769978be02862b.png)](https://habrastorage.org/files/399/207/5f0/3992075f0b7f4743b5769978be02862b.png)

При необходимости в проект можно подключить библиотеки NLog и NHibernate. Для этого нужно вызвать управление пакетами NuGet для проекта и включить решение плагина в список решений, где библиотека установлена.
[![Менеджер пакетов для проекта](https://habrastorage.org/files/766/491/e27/766491e276714f49812df237d24c7721.png)](https://habrastorage.org/files/766/491/e27/766491e276714f49812df237d24c7721.png)
[![Установка NHibernate](https://habrastorage.org/files/305/b2c/1aa/305b2c1aafc34c91a821832c783783f7.png)](https://habrastorage.org/files/305/b2c/1aa/305b2c1aafc34c91a821832c783783f7.png)
[![Установка NHibernate](https://habrastorage.org/files/dde/81b/1f3/dde81b1f3ee54450abca20e015ef0fd7.png)](https://habrastorage.org/files/dde/81b/1f3/dde81b1f3ee54450abca20e015ef0fd7.png)
После установки этих библиотек и их зависимостей нужно им задать параметр `CopyLocal = False`.

В результате должен получиться успешно собирающийся пустой проект плагина.

Также, для влития плагина в основную ветвь проекта нужно создать для него .nuspec файл по аналогии с остальными плагинами, выставить ему атрибут `Copy to Output Directory = Copy Always` и собрать инсталлятор вызовом `thinking-home/Setup/build-installer/build-msi.bat`.

При правильной конфигурации .nuspec файла инсталлятор должен собраться без ошибок.