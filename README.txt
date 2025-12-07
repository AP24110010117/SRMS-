#include <stdio.h>
#include <stdlib.h>

#define MAX 100

/* -------------------- STACK STRUCTURE -------------------- */
struct Stack {
    int arr[MAX];
    int top;
};

/* -------------------- FUNCTION PROTOTYPES -------------------- */
void initialize(struct Stack *s);
int isFull(struct Stack *s);
int isEmpty(struct Stack *s);
void push(struct Stack *s, int value);
int pop(struct Stack *s);
int peek(struct Stack *s);
void display(struct Stack *s);

/* -------------------- MAIN FUNCTION -------------------- */
int main() {
    struct Stack s;
    initialize(&s);

    int choice, value;

    while (1) {
        printf("\n========= STACK SIMULATION MENU =========\n");
        printf("1. Push\n");
        printf("2. Pop\n");
        printf("3. Peek (Top Element)\n");
        printf("4. Display Stack\n");
        printf("5. Check if Stack is Full\n");
        printf("6. Check if Stack is Empty\n");
        printf("7. Exit\n");
        printf("-----------------------------------------\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
        case 1:
            printf("Enter value to push: ");
            scanf("%d", &value);
            push(&s, value);
            break;

        case 2:
            value = pop(&s);
            if (value != -1)
                printf("Popped: %d\n", value);
            break;

        case 3:
            value = peek(&s);
            if (value != -1)
                printf("Top element: %d\n", value);
            break;

        case 4:
            display(&s);
            break;

        case 5:
            if (isFull(&s))
                printf("Stack is FULL\n");
            else
                printf("Stack is NOT full\n");
            break;

        case 6:
            if (isEmpty(&s))
                printf("Stack is EMPTY\n");
            else
                printf("Stack is NOT empty\n");
            break;

        case 7:
            printf("Exiting program...\n");
            exit(0);

        default:
            printf("Invalid choice! Try again.\n");
        }
    }
    return 0;
}

/* -------------------- FUNCTION DEFINITIONS -------------------- */

// Initialize stack
void initialize(struct Stack *s) {
    s->top = -1;
}

// Check if full
int isFull(struct Stack *s) {
    return s->top == MAX - 1;
}

// Check if empty
int isEmpty(struct Stack *s) {
    return s->top == -1;
}

// Push element
void push(struct Stack *s, int value) {
    if (isFull(s)) {
        printf("Error: Stack Overflow! Cannot push %d\n", value);
        return;
    }
    s->arr[++(s->top)] = value;
    printf("%d pushed onto the stack\n", value);
}

// Pop element
int pop(struct Stack *s) {
    if (isEmpty(s)) {
        printf("Error: Stack Underflow! Nothing to pop.\n");
        return -1;
    }
    return s->arr[(s->top)--];
}

// Peek element
int peek(struct Stack *s) {
    if (isEmpty(s)) {
        printf("Stack is empty — no top element.\n");
        return -1;
    }
    return s->arr[s->top];
}

// Display elements
void display(struct Stack *s) {
    if (isEmpty(s)) {
        printf("Stack is empty.\n");
        return;
    }

    printf("Stack elements (bottom to top): ");
    for (int i = 0; i <= s->top; i++)
        printf("%d ", s->arr[i]);

    printf("\n");
}
