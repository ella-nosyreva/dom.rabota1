#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <locale.h>

double* full_elements(double* ptr_array, int size);
double* calc_elements(double* ptr_array, int size);
int put_elements(double* ptr_array, int size);

int main(void) {
	system("chcp 1251 > nul");
	setlocale(LC_CTYPE, "RUS");

	double* ptr_array = NULL;
	double* new_array = NULL;
	int size = 0;

	printf("Введите размер массива: ");
	if (scanf("%d", &size) != 1 || size <= 0) {
		puts("error");
		return -1;
	}

	ptr_array = (double*)malloc((size_t)size * sizeof(double));
	if (ptr_array == NULL) {
		puts("error");
		return -1;
	}

	full_elements(ptr_array, size);

	puts("\nМассив до преобразования:");
	put_elements(ptr_array, size);

	new_array = calc_elements(ptr_array, size);
	if (new_array == NULL) {
		puts("error");
		free(ptr_array);
		return -1;
	}

	puts("\nМассив после преобразования:");
	put_elements(new_array, size);

	free(new_array);
	free(ptr_array);

	return 0;
}

double* full_elements(double* ptr_array, int size) {
	for (int i = 0; i < size; i++) {
		double x = 1.0 + i * 0.2;
		ptr_array[i] = sin(x) + 0.5 * cos(x);
	}
	return ptr_array;
}

double* calc_elements(double* ptr_array, int size) {
	double* res = (double*)malloc((size_t)size * sizeof(double));
	if (res == NULL) {
		return NULL;
	}

	for (int i = 0; i < size; i++) {
		res[i] = fabs(ptr_array[i]) * 2.0;
	}
	return res;
}

int put_elements(double* ptr_array, int size) {
	for (int i = 0; i < size; i++) {
		printf("[%d] = %.4lf\n", i, ptr_array[i]);
	}
	return 0;
}

# Лабораторная работа 1 (Домашнее задание)

## Условие задачи
Написать программу, которая выводит в консоль заданную геометрическую фигуру (спортивный инвентарь — гантель) с использованием функции `puts()`. Оформить вывод в виде рамки, используя символы `*`.

## 1. Алгоритм и блок-схема

### Алгоритм
1. **Начало**
2. Установить русскую локаль для корректного вывода текста (`setlocale`).
3. С помощью функции `puts()` вывести символы, образующие гантель.
4. **Конец**

### Блок-схема

<img width="222" height="362" alt="Диаграмма без названия drawio (3)" src="https://github.com/user-attachments/assets/61c963a9-1552-4bbb-8195-9bf5935609a2" />


## 2. Реализация программы

Исходный код программы: [namee.c](namee.c)

## 3. Результаты работы программы

**Пример работы программы (вывод гантели):**

dckvkd

## 4. Информация о разработчике

Носырева Элла 
БОТИ-261
