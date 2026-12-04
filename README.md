#include <stdio.h>

#define LOC 10
#define VEH 5

int capacity[VEH], demand[LOC];
int load[VEH] = {0};
int timeallowed[LOC];
int assignment[LOC];

int solve(int i)
{
    if (i == LOC)
        return 1;

    if (timeallowed[i] == 0)
    {
        assignment[i] = -1;
        return solve(i + 1);
    }

    for (int v = 0; v < VEH; v++)
    {
        if (load[v] + demand[i] <= capacity[v])
        {
            assignment[i] = v;
            load[v] += demand[i];

            if (solve(i + 1))
                return 1;

            load[v] -= demand[i];
            assignment[i] = -1;
        }
    }
    return 0;
}

int main()
{

    printf("\nEnter capacity of vehicles:\n");

    for (int v = 0; v < VEH; v++)
    {
        printf("Vehicle %d :", v + 1);
        scanf("%d", &capacity[v]);
    }

    printf("\nEnter demand of vehicles :\n");

    for (int i = 0; i < LOC; i++)
    {
        printf("Locations %d :", i + 1);
        scanf("%d", &demand[i]);
    }

    printf("\nEnter whether time allowed or not :\n");

    for (int i = 0; i < LOC; i++)
    {
        printf("Location %d :", i + 1);
        scanf("%d", &timeallowed[i]);
        assignment[i] = -1;
    }

    if (solve(0))
    {
        printf("\nValid Assignment:\n");

        for (int i = 0; i < LOC; i++)
        {
            if (assignment[i] == -1)
                printf("Location %d: Time Restricted\n", i + 1);
            else
                printf("Location %d -> Vehicle %d\n", i + 1, assignment[i] + 1);
        }
    }

    else
        printf("\n no valid assignment possible\n");

    return 0;
}
