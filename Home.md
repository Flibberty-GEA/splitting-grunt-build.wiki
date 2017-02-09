Welcome to the splitting-grunt-build wiki!

Используя модуль [load-grunt-config](https://www.npmjs.com/package/load-grunt-config), мы можем поместить конфиг для каждой из наших задач в отдельный файл. Это гораздо удобнее, чем хранить все настройки в одном большом Gruntfile.

Пример проекта с разбиением Gruntfile на отдельные файлы-таски:
* [Пересмотренное руководство по Grunt для начинающих: Хаб](https://habrahabr.ru/post/244721/)
* [Руководство по использованию Grunt для начинающих: пересмотренное издание](http://frontender.info/a-beginners-guide-to-grunt-redux/)

Как использовать **grunt.registerMultiTask** используя **load-grunt-config** в [issues](https://github.com/firstandthird/load-grunt-config/issues/98) на [GitHub](https://github.com/firstandthird/load-grunt-config).

Решение проблемы с настройкой cssmin, для удаления комментариев при минификации css - [Как правильно настроить grunt-contrib-cssmin?](https://toster.ru/q/302639). Нужно запускать cssmin с параметром **keepSpecialComments: 0**
>         cssmin: {
>             options: {
>                 keepSpecialComments: 0
>             },
>             files: {
>                 src: '...',
>                 dest: '...'
>             }
>         }

При этом, в данном случае, **options** перенаправляется в [clean-css](https://www.npmjs.com/package/clean-css). 

**Важно**: на данный момент мы не можем использовать **renameTask** вместе с [jit-grunt](https://www.npmjs.com/package/jit-grunt). Пруф - [Does not support renameTask](https://github.com/shootaroo/jit-grunt/issues/39). Поэтому либо отказываемся от renameTask, либо отказываемся от jit-grunt, грузим модули в грант по старинке:
> grunt.loadNpmTasks('grunt-contrib-cssmin');

и используем renameTask, например так:
>         grunt.renameTask('watch', 'delta');
>         grunt.registerTask('watch', ['build', 'delta']);

***

Дополнительные источники:
* [Самые нужные плагины для Grunt: Хаб](https://habrahabr.ru/post/251157/)
* [Еще один способ сжатия CSS файлов: Хаб](https://habrahabr.ru/post/250239/)