# Предназначение модели
Модель необходима для хранения данных о клиенте. 

# Структура модели Клиент
Наследуется от <a href="https://docs.djangoproject.com/en/2.2/topics/db/models/">models.Model</a>.


Название поля | Описание
------------- | ---------------
first_name         | Имя 
last_name   | Фамилия
middle_name | Отчество
birth_date | Дата рождения
location | Населенный пункт
street | Улица
house_number | Номер дома
apartment_number | Номер квартиры
actual_address | Фактический адрес проживания
birth_place | Место рождения
phone | Номер телефона
email | Email
citizenship | Гражданство
files | Файлы




# Структура валидаций
Название поля | Описание
------------- | ---------------
first_name         | models.CharField(verbose_name='Имя',max_length=100,null=False,blank=False)
last_name   | models.CharField(verbose_name='Фамилия',max_length=100,null=False,blank=False)
middle_name   | models.CharField(verbose_name='Отчество',max_length=100,null=False,blank=False,default=None)
birth_date | models.DateField(verbose_name='Дата рождения',null=False,blank=False)
location | models.CharField(verbose_name='Населенный пункт',max_length=100,null=False,blank=False)
street | models.CharField(verbose_name='Улица',max_length=100,null=False,blank=False)
house_number | models.CharField(verbose_name='Номер дома',max_length=100,null=False,blank=False)
apartment_number | models.CharField(verbose_name='Номер квартиры',max_length=100,null=True,blank=True,default=None)
actual_address | models.CharField(verbose_name='Фактический адрес проживания',max_length=100,null=True,blank=True,default=None)
birth_place|models.CharField(verbose_name='Место рождения',max_length=100,null=True,blank=True,default=None)
phone | models.CharField(verbose_name='Номер телефона',max_length=100,null=False,blank=False)
email | models.EmailField(verbose_name='Email',max_length=100,null=False,blank=False)
citizenship | models.CharField(verbose_name='Гражданство',max_length=100,null=False,blank=False)
files | models.ImageField(verbose_name='Файлы',null=True,blank=True,default=None)





# Связи модели
Отсутствуют
