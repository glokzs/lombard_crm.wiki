# Предназначение модели
Модель необходима для хранения Займа. 

# Структура модели Займа
Наследуется от <a href="https://docs.djangoproject.com/en/2.2/topics/db/models/">models.Model</a>.


Название поля | Описание
------------- | ---------------
client | Клиент (Внешний ключ)
pledge_item | Предмет залога (Внешний ключ)
client_amount | Запрашиваемая сумма
duration | Период
date_of_expire | Срок погашения займа
total_amount | Итоговая сумма кредита
created_at | Время создания




# Структура валидаций
Название поля | Описание
------------- | ---------------
client_amount | models.DecimalField(verbose_name='Запрашиваемая сумма',max_digits=20,decimal_places=10,null=False,blank=False,default=None)
duration | models.IntegerField(verbose_name='Период',default=5,null=False,)
date_of_expire | models.DateTimeField(verbose_name='Срок погашения займа',max_length=100,null=False,blank=False)
total_amount | models.DecimalField(verbose_name='Итоговая сумма кредита',max_digits=20,decimal_places=10,null=False,blank=False,default=None)
created_at | models.DateTimeField(auto_now_add=True,verbose_name='Время создания')

# Связи модели
Название поля | Описание
------------- | ---------------
name         | Название критерия
client |  models.ForeignKey('pawnshop.Client',related_name='loans',verbose_name='Клиент',on_delete=models.CASCADE,null=False,blank=False,default=None)
pledge_item |  models.ForeignKey('pawnshop.PledgeItem',related_name='loan',null=False,blank=False,default=None,verbose_name='Предмет залога',on_delete=models.CASCADE)

