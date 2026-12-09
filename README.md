<p align="center">
  <img src="assets/logo.jpg" alt="Chair" width="180">
</p>

<h1 align="center">Chair</h1>

<p align="center"><b>Платформа для барбершопов прямо в Telegram</b><br>
Клиенты записываются в пару нажатий, а барберы и шеф ведут весь салон с телефона.</p>

---

## Что это

Chair — система для барбершопов из двух частей:

- **Для клиентов** — Telegram-бот салона с приложением записи. Клиент выбирает мастера, услугу и свободное время. Бот присылает подтверждение и сообщает, когда мастер освободился.
- **Для сотрудников** — кабинет **Chair** в Telegram: записи, команда, услуги и ещё несколько разделов для управления салоном. Каждый сотрудник видит то, что положено его роли.

Ставить приложения не нужно: всё открывается внутри Telegram, на телефоне и на компьютере.

Одна платформа обслуживает много барбершопов. Каждый салон видит только свои данные.

## Как это устроено

```mermaid
flowchart LR
    C([Клиент]) --> CB[Бот салона<br/>и приложение записи]
    CB --> P[(Платформа Chair)]
    S([Барберы и шеф]) --> CH[Кабинет Chair<br/>в Telegram]
    CH --> P
    P -- «Вы записаны»,<br/>«Мастер свободен» --> C
    P -- «Новая запись»,<br/>«Клиент пришёл?» --> S
```

Подробнее: [как это работает](docs/how-it-works.md)

## Экраны кабинета Chair

<table>
  <tr>
    <td align="center"><img src="screenshots/01-bookings.png" width="220"><br><sub>Записи на день</sub></td>
    <td align="center"><img src="screenshots/02-month-calendar.png" width="220"><br><sub>Выбор любого дня</sub></td>
    <td align="center"><img src="screenshots/03-booking-card.png" width="220"><br><sub>Карточка записи</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/04-team.png" width="220"><br><sub>Команда</sub></td>
    <td align="center"><img src="screenshots/05-services.png" width="220"><br><sub>Услуги и цены</sub></td>
    <td align="center"><sub>🔒<br>Остальные разделы<br>показываются<br>только в рабочей версии</sub></td>
  </tr>
</table>

<sub>На скриншотах демонстрационные данные.</sub>

## Коротко о возможностях

| | |
|---|---|
| 📅 **Записи** | Календарь по дням и мастерам, запись клиента вручную, перенос, отмена |
| 💈 **Команда** | Найм и увольнение, роли: шеф, администратор, барбер |
| ✂️ **Услуги** | Каталог с фото, ценами и длительностью |
| 🔔 **Уведомления** | Клиенту и мастеру — прямо в Telegram |
| 🔒 **И не только** | Ещё несколько разделов для управления салоном — в рабочей версии |
| 🌐 **Языки** | Русский и узбекский (латиница и кириллица) |

## Технологии

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Telegram](https://img.shields.io/badge/Telegram_Mini_App-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

## Статус

Платформа работает в реальном барбершопе и развивается.

> [!NOTE]
> **Исходный код закрыт.** Рабочий проект хранится в приватном репозитории: это коммерческая разработка, и её код составляет коммерческую тайну.
> Здесь — только описание, схемы и скриншоты, без единой строчки кода.
