# Предназначение модели
Модель необходима для хранения подкатегорий товаров. 

# Структура модели Подкатегория
Наследуется от <a href="https://docs.djangoproject.com/en/2.2/topics/db/models/">models.Model</a>.


Название поля | Описание
------------- | ---------------
name         | Имя подкатегории 
category   | Родительская категория (Внешний ключ)
subcategory | Родительская подкатегория (Внешний ключ ссылающийся на себя)



# Структура валидаций
Название поля | Описание
------------- | ---------------
name | models.CharField(verbose_name='Имя подкатегории',max_length=100,null=False,blank=False,default=None)



# Связи модели
Название поля | Описание
------------- | ---------------
category | models.ForeignKey('pawnshop.Category',related_name='subcategories',null=True,blank=True,default=None,verbose_name='Родительская категория',on_delete=models.CASCADE)
subcategory |  models.ForeignKey('pawnshop.Subcategory',related_name='subcategories',null=True,blank=True,default=None,verbose_name='Родительская подкатегория',on_delete=models.CASCADE)
