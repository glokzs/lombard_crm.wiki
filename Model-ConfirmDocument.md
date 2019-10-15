# Предназначение модели
Модель необходима для хранения данных с документа клиента. 

# Структура модели Категория
Наследуется от <a href="https://docs.djangoproject.com/en/2.2/topics/db/models/">models.Model</a>.


Название поля | Описание
------------- | ---------------
client | Клиент (Внешний ключ)
document_type | Наименование категории 
iin | ИИН
serial_number| Серийный номер
given_by | Выдан кем
given_at | Дата выдачи
note | Примечание
image | Фотография


# Структура валидаций
Название поля | Описание
------------- | ---------------
document_type | models.CharField(verbose_name='Тип документа',max_length=100,null=False,blank=False)
iin | models.CharField(verbose_name='ИИН',max_length=100,null=False,blank=False,default=None)
serial_number | models.CharField(verbose_name='Серийный номер',max_length=100,null=False,blank=False)
given_by | models.CharField(verbose_name='Выдан кем',max_length=100,null=False,blank=False)
given_at | models.DateField(verbose_name='Дата выдачи',null=False,blank=False)
note | models.CharField(verbose_name='Примечание',max_length=100,null=True,blank=True,default=None)
image | models.ImageField(verbose_name='Фотография документа',null=True,blank=True,default=None)


# Связи модели
Название поля | Описание
------------- | ---------------
client | models.OneToOneField('pawnshop.Client',related_name='confirm_document',verbose_name='Клиент',on_delete=models.CASCADE,null=False,blank=False,default=None)