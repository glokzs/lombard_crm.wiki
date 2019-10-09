# Предназначение модели
Модель необходима для хранения пользователей(сотрудников). 

# Структура модели
Наследуется от <a href="https://docs.djangoproject.com/en/1.8/_modules/django/contrib/auth/models/">AbstractUser</a>.
Ниже поля которые добавлены или модифицированы и отличаются от стандартных(от производителя):

Название поля | Описание
------------- | ---------------
email         | email 
middle_name   | Отчество пользователя
user_type    | Тип прав пользователя
initial_password_changed_at   | Дата первоначальной смены пароля пользователя


# Структура валидаций
Название поля | Описание
------------- | ---------------
email         | unique
middle_name   | string, max_length = 100, Required=False
user_type    | choices, USER_TYPE_CHOICES 
initial_password_changed_at   | DateTimeField, Null=True, blank =True


# Связи модели
Отсутствуют
