# Лабораторная работа № 11 "Структуры данных"
Выведите сведения о машинах, зарегистрированных более года назад и имеющих грузоподъёмность более 3 тонн
Поля записи: 
* код марки автомобиля(int)
* код производителя(int)
* грузоподъёмность
* год выпуска
* дата регистрации
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <locale.h>

typedef struct {
	int day;
	int month;
	int year;
} Data; 
typedef struct {
	int brand_code;
	int pr_code;
	double cargo;
	int year;
	Data registr;
} Machinka;

void input_machina(int n, Machinka* t)
{
	printf("--- Грузовик #%d ---\n", n);
	printf("Код марки автомобиля: ");
	scanf("%d", &t->brand_code);
	printf("Код производителя: ");
	scanf("%d", &t->pr_code);
	printf("Грузоподъёмность(тонны): ");
	scanf("%lf", &t->cargo);
	printf("Год выпуска: ");
	scanf("%d", &t->year);
	printf("Дата регистрации (дд мм гггг): ");
	scanf("%d %d %d", t->registr.day, t->registr.month, t->registr.year);

}
int suits(Machinka t, Data today)
{
    if (t.cargo <= 3.0) {
        return 0;
    }

    int y = t.registr.year + 1;
    if (today.year > y) {
        return 1;
    }
    if (today.year < y) {
        return 0;
    }
    if (today.month > t.registr.month) {
        return 1;
    }
    if (today.month < t.registr.month) {
        return 0;
    }
    return today.day > t.registr.day;
}

void print_truck(const Machinka* t)
{
    printf("Марка: %d, производитель: %d, грузоподъёмность: %.1f т, "
        "год выпуска: %d, регистрация: %02d.%02d.%d\n",
        t->brand_code, t->pr_code, t->cargo,
        t->year, t->registr.day, t->registr.month, t->registr.year);
}

int main(void)
{
    setlocale(LC_CTYPE, "RUS");
    Machinka a, b, c;
    Data today;

    time_t raw = time(NULL);
    struct tm* tm = localtime(&raw);
    today.day = tm->tm_mday;
    today.month = tm->tm_mon + 1;
    today.year = tm->tm_year + 1900;

    input_truck(1, &a);
    input_truck(2, &b);
    input_truck(3, &c);

    printf("\nМашины, зарегистрированные более года назад "
        "с грузоподъёмностью более 3 тонн:\n");

    int found = 0;
    if (suits(a, today)) { 
        print_truck(&a); 
        found++; 
    }
    if (suits(b, today)) { 
        print_truck(&b); 
        found++; 
    }
    if (suits(c, today)) { 
        print_truck(&c); 
        found++; 
    }

    if (!found) {
        printf("таких машин нет\n");
    }
    return 0;
}
```
