# GlassMenu 0.1.0 (Minecraft 1.21.4, Fabric)

СТАТУС: Java-код НЕ компілювався і НЕ запускався в Minecraft. Шейдери перевірені окремим рендером (Mesa OpenGL).

## Збірка на Windows 11
1. Встанови JDK 21 та Gradle 8.12.
2. У папці проєкту: `gradle build`
3. JAR: `build/libs/glassmenu-0.1.0.jar` (не файл *-sources).

## Збірка без встановлення (GitHub)
Завантаж вміст папки (разом із .github) у репозиторій. Actions -> build -> Artifacts -> glassmenu-jar.

## Встановлення
Fabric Loader 0.16.10+, Fabric API для 1.21.4. Поклади JAR у mods.

## Вигляд
Фон у меню поза світом: чорний із рухомими білими лініями. Скляні лише кнопки.
Якщо лишився старий config/glassmenu/config.json, видали його, щоб отримати нову яскравість.

## Ще не зроблено
Власний дизайн рядків серверів; анімація натискання; Sodium не тестувався.
