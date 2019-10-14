# Предназначение модели
Модель необходима для хранения пользователей(сотрудников). 

# Структура модели Категория
Наследуется от <a href="https://docs.djangoproject.com/en/2.2/topics/db/models/">models.Model</a>.


Название поля | Описание
------------- | ---------------
name         | Наименование категории 
interest_rate   | Процентная ставка



# Структура валидаций
Название поля | Описание
------------- | ---------------
name         | models.CharField( verbose_name='Имя категории', max_length=100, null=False, blank=False, default=None)
interest_rate   | models.DecimalField(verbose_name='Процентная ставка', max_digits=3, decimal_places=1, null=False, blank=False, default=None)



# Связи модели
Отсутствуют
