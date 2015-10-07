# Правила именования в проекте
***

## URL
* Методы API: `/api/{pluginAlias}/{methodAlias}`
* Ресурсы виджетов `/widgets/{pluginAlias}/{filePath}`
* Ресурсы web-apps `/webapp/{pluginAlias}/{filePath}`

МОДУЛИ
	`{PluginAlias}.{ModuleAlias}`

СОБЫТИЯ ПРЕДСТАВЛЕНИЙ
	`this.trigger('{pluginAlias}:{eventName}');`

ЗАПРОСЫ
	`app.request('{requestType}:{pluginAlias}:{requestName}')`
	`{requestType}`:	get	: без асинхронного обращения к серверу
			load	: асинхронное обращение к серверу для получения данных
			update	: асинхронное обращение к серверу для отправки данных


организация проекта
	компиляция плагинов
		`..\build\Debug\<название.плагина>`
		ставим всем элементам References свойство `Copy Local = false`