# Документація до проекту "Тортики для Robot_Dreams"

## Ідея проекту
Цей проект призначений для ведення обліку тортиків, які компанія Robot_Dreams випекла до свого 4-річчя. Програма дозволяє зберігати інформацію про різні смаки, калорійність, ціну та кількість тортиків на складі. Вона також підраховує загальну кількість тортиків, загальну калорійність, кількість унікальних смаків, наявність шоколадних тортів, а також визначає, який торт має найвищу калорійність.

## Постановка задачі
1. Зберігати дані про різні тортики (смак, калорії, ціна, кількість).
2. Підраховувати загальну кількість тортиків.
3. Обчислювати загальну калорійність всіх тортиків.
4. Підраховувати кількість унікальних смаків.
5. Визначати наявність шоколадного торта.
6. Визначати, який торт має найвищу калорійність.

## Інструкції зі складання та виконання

### Необхідні інструменти
- **.NET SDK**: Скачайте та встановіть [посилання на .NET SDK](https://dotnet.microsoft.com/download).

### Кроки для компіляції
1. Створіть новий проект:
   ```bash
   dotnet new console -n RobotDreamsCakes
   cd RobotDreamsCakes```
2. Відкрийте файл `Program.cs` у редакторі.

3. Замініть вміст файлу на наданий код:

```bash
 using System;using System.Linq;using System.Text;class P { static void Main() { Console.OutputEncoding = Encoding.UTF8; var cakes = new[] { new { Flavor = "Ванільний", Calories = 250, Price = 5.0, Stock = 10 }, new { Flavor = "Шоколадний", Calories = 300, Price = 6.0, Stock = 5 }, new { Flavor = "Полуничний", Calories = 230, Price = 4.5, Stock = 8 }, new { Flavor = "Лимонний", Calories = 220, Price = 4.0, Stock = 12 }, new { Flavor = "Червоний оксамит", Calories = 350, Price = 7.0, Stock = 7 } }; var totalCakes = cakes.Sum(c => c.Stock); var totalCalories = cakes.Sum(c => c.Calories * c.Stock); var uniqueFlavors = cakes.Select(c => c.Flavor).Distinct().Count(); var ch = cakes.FirstOrDefault(c => c.Flavor == "Шоколадний"); var highest = cakes.OrderByDescending(c => c.Calories).First(); Console.WriteLine($"Загальна кількість: {totalCakes}, Калорії: {totalCalories}, Унікальні смаки: {uniqueFlavors}, Шоколадні: {ch?.Stock},Maxкількість калорій: {highest.Flavor} ({highest.Calories})"); } }
```
4.Збережіть зміни.

## Кроки для виконання
1. У терміналі, у каталозі проекту, запустіть команду:
```bash
dotnet run
```
2.Програма виведе інформацію про тортики.

# Демонстрація
1. Скріншот структури проекту в IDE.
![Screenshot_8](https://github.com/user-attachments/assets/c637cc63-ef6f-49b8-a0fa-dde4e9991e35)
2.Скріншот виводу програми після виконання.
![Screenshot_7](https://github.com/user-attachments/assets/7a31cd0c-5de8-4426-a3ac-6168f19a9e7d)



