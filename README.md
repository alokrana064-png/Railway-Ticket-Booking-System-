# Railway-Ticket-Booking-System-
A railway ticket booking system developed using c programming and queue data structure 
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define NUM_TRAINS 3
#define SEATS_PER_TRAIN 5   


typedef struct Passenger {
    int pnr;
    char name[50];
    int age;
    int seatNo;                 
    struct Passenger *next;     
} Passenger;

/* ---------------- Queue (linked list) ---------------- */
typedef struct {
    Passenger *front;
    Passenger *rear;
    int count;
} Queue;

/* ---------------- Train ---------------- */
typedef struct {
    int number;
    char name[40];
    char source[30];
    char destination[30];
    Passenger *seats[SEATS_PER_TRAIN];  
    Queue waiting;
} Train;

Train trains[NUM_TRAINS];
int nextPNR = 1001;

/* ================= Queue operations ================= */

void initQueue(Queue *q) {
    q->front = q->rear = NULL;
    q->count = 0;
}

int isEmpty(Queue *q) {
    return q->front == NULL;
}


void enqueue(Queue *q, Passenger *p) {
    p->next = NULL;
    if (q->rear == NULL) {         
        q->front = q->rear = p;
    } else {
        q->rear->next = p;
        q->rear = p;
    }
    q->count++;
}


Passenger *dequeue(Queue *q) {
    if (isEmpty(q))
        return NULL;
    Passenger *p = q->front;
    q->front = p->next;
    if (q->front == NULL)           
        q->rear = NULL;
    p->next = NULL;
    q->count--;
    return p;
}


int queuePosition(Queue *q, int pnr) {
    int pos = 1;
    for (Passenger *cur = q->front; cur != NULL; cur = cur->next, pos++)
        if (cur->pnr == pnr)
            return pos;
    return 0;
}


Passenger *removeFromQueue(Queue *q, int pnr) {
    Passenger *prev = NULL, *cur = q->front;
    while (cur != NULL && cur->pnr != pnr) {
        prev = cur;
        cur = cur->next;
    }
    if (cur == NULL)
        return NULL;

    if (prev == NULL)
        q->front = cur->next;       
    else
        prev->next = cur->next;
    if (cur == q->rear)
        q->rear = prev;             
    q->count--;
    cur->next = NULL;
    return cur;
}


void initTrains(void) {
    int numbers[NUM_TRAINS] = {12001, 12952, 22439};
    const char *names[NUM_TRAINS] = {"Shatabdi Express", "Rajdhani Express", "Vande Bharat"};
    const char *src[NUM_TRAINS] = {"Dehradun", "Delhi", "Delhi"};
    const char *dst[NUM_TRAINS] = {"Delhi", "Mumbai", "Katra"};

    for (int i = 0; i < NUM_TRAINS; i++) {
        trains[i].number = numbers[i];
        strcpy(trains[i].name, names[i]);
        strcpy(trains[i].source, src[i]);
        strcpy(trains[i].destination, dst[i]);
        for (int s = 0; s < SEATS_PER_TRAIN; s++)
            trains[i].seats[s] = NULL;
        initQueue(&trains[i].waiting);
    }
}

int availableSeats(Train *t) {
    int free = 0;
    for (int s = 0; s < SEATS_PER_TRAIN; s++)
        if (t->seats[s] == NULL)
            free++;
    return free;
}


int findFreeSeat(Train *t) {
    for (int s = 0; s < SEATS_PER_TRAIN; s++)
        if (t->seats[s] == NULL)
            return s;
    return -1;
}

Train *findTrain(int number) {
    for (int i = 0; i < NUM_TRAINS; i++)
        if (trains[i].number == number)
            return &trains[i];
    return NULL;
}
int readInt(const char *prompt) {
    int x;
    printf("%s", prompt);
    while (scanf("%d", &x) != 1) {
        int c;
        while ((c = getchar()) != '\n' && c != EOF)
            ;
        if (c == EOF)
            exit(0);
        printf("Invalid input. %s", prompt);
    }
    return x;
}

Train *askTrain(void) {
    int num = readInt("Enter train number: ");
    Train *t = findTrain(num);
    if (t == NULL)
        printf("No train with number %d.\n", num);
    return t;
}


void showTrains(void) {
    printf("\n%-8s %-20s %-10s %-10s %-6s %-8s\n",
           "Train", "Name", "From", "To", "Free", "Waiting");
    printf("----------------------------------------------------------------\n");
    for (int i = 0; i < NUM_TRAINS; i++) {
        Train *t = &trains[i];
        printf("%-8d %-20s %-10s %-10s %-6d %-8d\n", t->number, t->name,
               t->source, t->destination, availableSeats(t), t->waiting.count);
    }
}

void bookTicket(void) {
    showTrains();
    Train *t = askTrain();
    if (t == NULL)
        return;

    Passenger *p = malloc(sizeof(Passenger));
    if (p == NULL) {
        printf("Memory error.\n");
        return;
    }
    printf("Enter passenger name: ");
    scanf(" %49[^\n]", p->name);
    p->age = readInt("Enter age: ");
    if (p->age <= 0 || p->age > 120) {
        printf("Invalid age. Booking cancelled.\n");
        free(p);
        return;
    }
    p->pnr = nextPNR++;
    p->next = NULL;

    int seat = findFreeSeat(t);
    if (seat != -1) {
        p->seatNo = seat + 1;
        t->seats[seat] = p;
        printf("\nTicket CONFIRMED. PNR: %d | Seat: %d | Train: %d %s\n",
               p->pnr, p->seatNo, t->number, t->name);
    } else {
        p->seatNo = 0;
        enqueue(&t->waiting, p);
        printf("\nTrain full. Added to WAITING LIST. PNR: %d | WL position: %d\n",
               p->pnr, t->waiting.count);
    }
}

void cancelTicket(void) {
    int pnr = readInt("Enter PNR to cancel: ");

    for (int i = 0; i < NUM_TRAINS; i++) {
        Train *t = &trains[i];

        for (int s = 0; s < SEATS_PER_TRAIN; s++) {
            if (t->seats[s] != NULL && t->seats[s]->pnr == pnr) {
                printf("Ticket %d (%s, seat %d) cancelled.\n",
                       pnr, t->seats[s]->name, s + 1);
                free(t->seats[s]);
                t->seats[s] = NULL;

                Passenger *w = dequeue(&t->waiting);
                if (w != NULL) {
                    w->seatNo = s + 1;
                    t->seats[s] = w;
                    printf("Waiting passenger %s (PNR %d) is now CONFIRMED on seat %d.\n",
                           w->name, w->pnr, w->seatNo);
                }
                return;
            }
        }

        Passenger *w = removeFromQueue(&t->waiting, pnr);
        if (w != NULL) {
            printf("Waiting-list ticket %d (%s) cancelled.\n", pnr, w->name);
            free(w);
            return;
        }
    }
    printf("PNR %d not found.\n", pnr);
}

void checkPNR(void) {
    int pnr = readInt("Enter PNR: ");
    for (int i = 0; i < NUM_TRAINS; i++) {
        Train *t = &trains[i];
        for (int s = 0; s < SEATS_PER_TRAIN; s++) {
            if (t->seats[s] != NULL && t->seats[s]->pnr == pnr) {
                Passenger *p = t->seats[s];
                printf("PNR %d: %s, age %d | Train %d %s | CONFIRMED, seat %d\n",
                       p->pnr, p->name, p->age, t->number, t->name, p->seatNo);
                return;
            }
        }
        int pos = queuePosition(&t->waiting, pnr);
        if (pos > 0) {
            printf("PNR %d | Train %d %s | WAITING LIST, position %d\n",
                   pnr, t->number, t->name, pos);
            return;
        }
    }
    printf("PNR %d not found.\n", pnr);
}

void showTrainDetails(void) {
    Train *t = askTrain();
    if (t == NULL)
        return;

    printf("\n%d %s (%s -> %s)\n", t->number, t->name, t->source, t->destination);
    printf("Confirmed passengers:\n");
    int any = 0;
    for (int s = 0; s < SEATS_PER_TRAIN; s++) {
        if (t->seats[s] != NULL) {
            printf("  Seat %d: %-20s age %-3d PNR %d\n", s + 1,
                   t->seats[s]->name, t->seats[s]->age, t->seats[s]->pnr);
            any = 1;
        }
    }
    if (!any)
        printf("  (none)\n");

    printf("Waiting list (front -> rear):\n");
    if (isEmpty(&t->waiting)) {
        printf("  (empty)\n");
        return;
    }
    int pos = 1;
    for (Passenger *cur = t->waiting.front; cur != NULL; cur = cur->next)
        printf("  WL %d: %-20s age %-3d PNR %d\n", pos++, cur->name, cur->age, cur->pnr);
}

void freeAll(void) {
    for (int i = 0; i < NUM_TRAINS; i++) {
        for (int s = 0; s < SEATS_PER_TRAIN; s++)
            free(trains[i].seats[s]);
        while (!isEmpty(&trains[i].waiting))
            free(dequeue(&trains[i].waiting));
    }
}

int main(void) {
    initTrains();
    int choice;
    do {
        printf("\n===== RAILWAY TICKET BOOKING SYSTEM =====\n");
        printf("1. Show trains\n");
        printf("2. Book ticket\n");
        printf("3. Cancel ticket\n");
        printf("4. Check PNR status\n");
        printf("5. Show passengers & waiting list of a train\n");
        printf("6. Exit\n");
        choice = readInt("Enter choice: ");

        switch (choice) {
            case 1: showTrains(); break;
            case 2: bookTicket(); break;
            case 3: cancelTicket(); break;
            case 4: checkPNR(); break;
            case 5: showTrainDetails(); break;
            case 6: printf("Thank you!\n"); break;
            default: printf("Invalid choice.\n");
        }
    } while (choice != 6);

    freeAll();
    return 0;
}