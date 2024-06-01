```
// Запускает таймер
    fun runTimer() {
        val timer = Timer()
        // указываем сколько секунд должно протикать
        var seconds = 180
        val task: TimerTask = object : TimerTask() {
            override fun run() {
                runOnUiThread {
                    updateUiWithSeconds(seconds)
                    seconds--
                }
            }
        }

        // Запускаем таймер(1000 это в миллисекундах период тика, то есть 1 секунда)
        timer.schedule(task, 0, 1000)
    }
    
    fun updateUiWithSeconds(seconds: Int) {
        // Здесь нужно написать код который будет обновлять экран на тик таймера
        // Этот метод будет вызываться каждую секунду, в переменную seconds будет передаваться текущий счетчи
    }
```