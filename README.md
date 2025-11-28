# Отправка уведомлений Telegram для Laravel

## Установка

Вы можете установить пакет через composer:

```bash
composer require gkosarintsev/laravel-laravel-telegram-module-module
```

## Настройка вашего бота Telegram

Зайдите [@BotFather](https://core.telegram.org/bots#6-botfather) и сгенерируйте токен Bot API.

Добавьте в конфигурацию

```php
# config/services.php

'laravel-telegram-module-bot-api' => [
    'token' => env('TELEGRAM_BOT_TOKEN', 'YOUR BOT TOKEN HERE')
],
```

### Пример использования

```php
use NotificationChannels\Telegram\TelegramMessage;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification
{
    public function via($notifiable)
    {
        return ["telegram"];
    }

    public function toTelegram($notifiable)
    {
        $url = url('/invoice/' . $notifiable->invoice->id);

        return TelegramMessage::create()
            // Optional recipient user id.
            ->to($notifiable->telegram_user_id)

            // Markdown supported.
            ->content("Hello there!")
            ->line("Your invoice has been *PAID*")
            ->lineIf($notifiable->amount > 0, "Amount paid: {$notifiable->amount}")
            ->line(sprintf("Thank you, ".TelegramMessage::escapeMarkdown("$user->name!"))

            // (Optional) Blade template for the content.
            // ->view('notification', ['url' => $url])

            // (Optional) Inline Buttons
            ->button('View Invoice', $url)
            ->button('Download Invoice', $url);

            // (Optional) Conditional notification.
            // Only send if amount is greater than 0. Otherwise, don't send.
            // ->sendWhen($notifiable->amount > 0)

            // (Optional) Inline Button with Web App
            // ->buttonWithWebApp('Open Web App', $url)

            // (Optional) Inline Button with callback. You can handle callback in your bot instance
            // ->buttonWithCallback('Confirm', 'confirm_invoice ' . $this->invoice->id)
    }
}
```

### Прикрепить фото

```php
public function toTelegram($notifiable)
{
    return TelegramFile::create()
        ->to($notifiable->telegram_user_id) // Optional
        ->content('Awesome *bold* text and [inline URL](http://www.example.com/)')
        ->file('/storage/archive/6029014.jpg', 'photo'); // local photo
}
```

### Прикрепить документ

```php
public function toTelegram($notifiable)
{
    return TelegramFile::create()
        ->to($notifiable->telegram_user_id) // Optional
        ->content('Did you know we can set a custom filename too?')
        ->document('https://file-examples-com.github.io/uploads/2017/10/file-sample_150kB.pdf', 'sample.pdf');

        // You may also send document content on-fly.
        // ->document('Hello Text Document Content', 'hello.txt');
}
```

### Обработка исключений

#### Использование события NotificationFailed

> Вы можете слушать событие `Illuminate\Notifications\Events\NotificationFailed`, которое передаёт массив `$data` с ключами `to`, `request` и `exception`.

Пример слушателя:
```php
use Illuminate\Notifications\Events\NotificationFailed;

class HandleNotificationFailure
{
    public function handle(NotificationFailed $event)
    {
        if ($event->channel !== 'laravel-telegram-module') {
            return;
        }

        // Log the error / notify administrator or disable notification channel for the user, etc.
        \Log::error('Telegram notification failed', [
            'chat_id' => $event->data['to'],
            'error' => $event->data['exception']->getMessage(),
            'request' => $event->data['request']
        ]);
    }
}
```
### Отправить уведомление пользователю

```php
use Illuminate\Support\Facades\Notification;

Notification::route('laravel-telegram-module', 'TELEGRAM_CHAT_ID')
    ->notify(new InvoicePaid($invoice));
```

## Тестирование

```bash
$ composer test
```
