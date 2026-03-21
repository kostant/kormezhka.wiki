## Шаг 1. Добавить зависимости
Необходимо удостовериться что в build.gradle.kts добавлены строчки
```
implementation("com.squareup.retrofit2:retrofit:2.9.0")
implementation("com.squareup.retrofit2:converter-gson:2.9.0")
```
внутри dependencies
Если их нет необходимо их добавить
## Шаг 2. Узнать контракт выполняемого запроса(формат запроса и ответа)
Мы хотим выполнять определенный запрос на сервер. Чтобы его выполнить нам нужно знать
1. Url запроса, например "http://pargevdotnet.ru/reg/"
2. Метод запроса, GET или POST
3. Формат запроса, какие поля нужно передавать в запросе
Например для регистрации нужно указать login и password в формате JSON
```
{
    "login": "admin",
    "password": "admin"
}
```
4. Формат ответа, в каком формате нам придут данные с сервера
Например для регистрации данные приходят в следующем формате:
```
{
    "regStatus": 1
}
```
где regStatus == 1 означает что регистрация завершилась успешно, отличное от 1 значение значит зарегистрироваться не удалось
## Шаг 3. Создать модельки для запросов и ответов сервера
Необходимо создать 2 файла - котлин класса. Первый будет содержать поля запроса, они с помощью библиотеки будут добавляться в запросы. Второй - поля ответа сервера, их Retrofit будет заполнять из ответа сервера. 
Имена полей и тип этих полей должны в точности повторять имена и типы полей в запросе/ответе сервера
Пример модельки для запроса регистрации:
```
data class User(
    val login: String,
    val password: String
)
```
Пример модельки для ответа сервера:
```
data class RegistrationResponse(
    val regStatus: Int
)
```
## Шаг 4. Добавить контракт запроса в файл-интерфейс
Необходимо проверить есть ли у вас в проекте файл ApiService, если нет необходимо его создать. В нем будут содержаться контракты всех запросов приложения. Изначально файл должен выглядеть так:
```
interface ApiService {
}
```
Чтобы добавить в него контракт запроса необходимо добавить функцию следующего формата
```
interface ApiService {
    @POST("reg/")
    fun createUser(@Body user: User): Call<RegistrationResponse>
}
```
где
* `POST` - метод запроса, необходимо указать GET или POST
* `reg/` - путь запроса, т.е. та часть которая идет после имени хоста(в "http://pargevdotnet.ru/reg/" http://pargevdotnet.ru - имя хоста, reg/ - путь)
* createUser - имя метода, может быть любым, желательно должно передавать суть запроса
* `@Body user: User` вместо User необходимо указать ваш класс с полями запроса
* `Call<RegistrationResponse>` вместо RegistrationResponse нужно указать имя вашего класса с полями ответа
## Шаг 5. Добавить класс-фабрику
Проверить есть ли у вас класс-фабрика Retrofit в проекте, если нет добавить, должна содержать следующий код
```
object RetrofitClient {
    private const val BASE_URL = "http://pargevdotnet.ru/"

    private val retrofit by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }

    val apiService: ApiService by lazy {
        retrofit.create(ApiService::class.java)
    }
}
```
вместо `http://pargevdotnet.ru/` указать имя хоста вашего сервера
## Шаг 6. Добавить имплементацию протокола Callback на экран
На экран, на котором будет выполняться запрос добавить имплементацию протокола Callback, Пример для экрана CreateActivity:
```
import retrofit2.Callback

class CreateActivity : AppCompatActivity(), Callback<RegistrationResponse> {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.dialog_window)
    }
}
```
После добавления появится ошибка, необходимо реализовать методы onResponse и onFailure
Проще всего это сделать через Show Context Actions -> Implement methods
```
class CreateActivity : AppCompatActivity(), Callback<RegistrationResponse> {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.dialog_window)
    }

    override fun onResponse(
        call: Call<RegistrationResponse>,
        response: Response<RegistrationResponse>
    ) {
        val model = response.body()
        if(model != null) {
            // Обработать результат запроса
            // В model будет лежать результат запроса
        }
    }

    override fun onFailure(call: Call<RegistrationResponse>, t: Throwable) {
        // Здесь обработать ошибку, например показать Snackbar
    }
}
```
Метод onResponse будет вызываться при успешном выполнении запроса, в нем необходимо описать логику которая будет выполняться после получения результата запроса
Метод onFailure будет вызываться в случае ошибки, например если нет интернета
## Шаг 7. Вызвать запрос в коде
Добавить вызов запроса, например на клик по кнопке
```
fun onClick(view: View) {
        val user = User("admin11", "admin11")
        RetrofitClient.apiService.createUser(user).enqueue(this)
}
```