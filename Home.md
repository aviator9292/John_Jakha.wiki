#include <cs50.h>
#include <stdio.h>
#include <string.h>

int main(void) 
{
    ReservationQ allReservations[MaxReserves];
    int numReservations = 0;
    
    char command[20];
    char input[20];
    
    while( fgets(input, 19, stdin)) {
        
        sscanf(input, "%s", command);
        
        if ( strncmp(command, "quit", 5) == 0) {
            printf("\n\nBreaking...\n");
            break;
            
        } else if ( strncmp(command, "print", 6) == 0) {
            PrintList();
            
        } else if ( strncmp(command, "add", 4) == 0) {
                AddReservation();
        }
    }
    return 0;
}