На экранах, на которых у нас есть некоторый список повторяющихся элементов, при этом этот список динамический(например данные приходят с бекенда и элементов может быть разное количество в разные моменты времени) мы используем компонент RecyclerView. RecyclerView позволяет отобразить данные в виде таблицы из повторяющихся элементов, в которой нам нужно создать верстку только одной ячейки, и эту ячейку мы можем переиспользовать множество раз в зависимости от того сколько у нас элементов в таблице. То есть не верстаем каждую ячейку а верстаем одну и переиспользуем с помощью RecyclerView.
Для реализации такого списка нужно выполнить следующие шаги:
* Добавить компонент RecyclerView на верстку исходного экрана
* Сверстать в отдельном файле ячейку таблицы
* Создать класс ViewHolder для ячейки
* Создать класс Adapter для связывания данных и верстки
* Связать RecyclerView и Adapter и привязать LayoutManager в зависимости от того, как ячейки будут располагаться относительно друг друга

# Добавить компонент RecyclerView на верстку исходного экрана
Все просто на верстку экрана на котором у нас располагается таблица добавляем компонент RecyclerView, расположение и размер указываем какой необходим для таблицы, чаще всего это будет ширина и высота match_parent если таблица занимает весь экран.
Пример экрана у которого таблица занимает весь экран
```
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>

</FrameLayout>
```
# Сверстать в отдельном файле ячейку таблицы
Создаем отдельный файл верстки. Например item_user.xml, в нем верстаем только ячейку. Пример простой ячейки в которой отображается картинка и текст
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <ImageView
        android:id="@+id/avatarImageView"
        android:layout_width="44dp"
        android:layout_height="44dp"
        android:layout_gravity="center_vertical"/>

    <TextView
        android:id="@+id/nameTextView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_gravity="center_vertical"/>

</LinearLayout>
```
# Создать класс ViewHolder для ячейки
Теперь необходимо создать класс который будет наследоваться от класса ViewHolder и хранить ссылки на все изменяемые элементы ячейки и через который мы будем ее конфигурировать. Пример для нашей ячейки
```
class UserViewHolder(itemView: View) : ViewHolder(itemView) {
    val avatarImageView: ImageView
    val nameTextView: TextView
    init {
        avatarImageView = itemView.findViewById(R.id.avatarImageView)
        nameTextView = itemView.findViewById(R.id.nameTextView)
    }
}
```
Все элементы, которые мы будем изменять для разных ячеек нужно хранить в отдельном поле внутри класса и инициализировать с помощью findViewById, как avatarImageView и nameTextView в примере выше
# Создать класс Adapter для связывания данных и верстки
Необходимо создать класс, который наследует класс Adapter и реализует методы onCreateViewHolder, getItemCount, onBindViewHolder
Пример адаптера для UserViewHolder
```
class UsersAdapter: Adapter<UserViewHolder>() {
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): UserViewHolder {
        // Здесь необходимо создать ViewHolder используя файл верстки
        val itemView = LayoutInflater.from(parent.context).inflate(R.layout.item_user, parent, false)
        return UserViewHolder(itemView)
    }

    override fun getItemCount(): Int {
        // Тут необходимо вернуть число - количество ячеек в таблице,
        // пока возвращаем заглушку - 10
        return 10
    }

    override fun onBindViewHolder(holder: UserViewHolder, position: Int) {
        // Здесь будет логика, которая будет конфигурировать конкретную ячейку и выставлять
        // нужную аватарку имя и тд
        // Пока оставляем пустым
    }
}
```
# Связать RecyclerView и Adapter и привязать LayoutManager
```
class UsersActivity: AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_users)

        // получаем ссылку на RecyclerView
        val recyclerView: RecyclerView = findViewById(R.id.recyclerView)

        // Создаем Adapter и привязываем его к RecyclerView
        val adapter = UsersAdapter()
        recyclerView.adapter = adapter

        // Создаем LayoutManager и привязываем его к RecyclerView
        // LinearLayoutManager значит что ячейки будут располагаться вертикально последовательно
        recyclerView.layoutManager = LinearLayoutManager(this)
    }
}
```

После этого у нас на экране должны отобразиться 10 одинаковых ячеек с возможностью скролла