# Предназначение модели
Модель необходима для хранения критерий товаров. 

# Структура модели Категория
Наследуется от <a href="https://docs.djangoproject.com/en/2.2/topics/db/models/">models.Model</a>.


Название поля | Описание
------------- | ---------------
name         | Название критерия
category | Относится к категории (Внешний ключ)




# Структура валидаций
Название поля | Описание
------------- | ---------------
name | models.CharField(verbose_name='Название критерия',max_length=100,null=False,blank=False,default=None)


# Связи модели
Название поля | Описание
------------- | ---------------
name         | Название критерия
category | models.ManyToManyField('pawnshop.Category',related_name='criteria_list',verbose_name='Относится к категории')

