#include <stdio.h>
#include <stdint.h>

typedef void (*task_fn)(void);

typedef struct {
    task_fn run;
    uint8_t ready;
} task_t;

void task_display() { printf("[DISPLAY] Update screen\n"); }
void task_motor()   { printf("[MOTOR] Adjust speed\n"); }
void task_radio()   { printf("[RADIO] Sync data\n"); }

task_t tasks[] = {
    {task_display, 1},
    {task_motor,   1},
    {task_radio,   1}
};

void kernel_run()
{
    for (int i = 0; i < 3; i++)
        if (tasks[i].ready) tasks[i].run();
}

int main()
{
    for (int t = 0; t < 10; t++)
        kernel_run();

    return 0;
}
