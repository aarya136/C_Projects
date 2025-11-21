# C_Projects
CODE

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Structure of supermart
struct supermart {
    char product[20];
    char company[20];
    int available_quantity;
    float price;
};

int main() {

    struct supermart sup[100];
    char company[30];

    int i, input, count;
    i = input = count = 0;

    while (input != 5) {

        printf("\n\n**###### WELCOME TO SUPERMART #####**\n");
        printf("\n1. Add product information");
        printf("\n2. Display product information");
        printf("\n3. List all products of a given company");
        printf("\n4. List the count of products in the supermart");
        printf("\n5. Exit");

        printf("\n\nEnter one of the above: ");
        scanf("%d", &input);

        switch (input) {

        // Add product
        case 1:
            printf("Enter product name = ");
            scanf("%s", sup[count].product);

            printf("Enter company name = ");
            scanf("%s", sup[count].company);

            printf("Enter available quantity = ");
            scanf("%d", &sup[count].available_quantity);

            printf("Enter price = ");
            scanf("%f", &sup[count].price);

            count++; 
            break;

        // Display all product information
        case 2:
            printf("\nYou have entered the following information:\n");
            for (i = 0; i < count; i++) {
                printf("\nProduct name = %s", sup[i].product);
                printf("\nCompany name = %s", sup[i].company);
                printf("\nAvailable quantity = %d", sup[i].available_quantity);
                printf("\nPrice = %.2f\n", sup[i].price);
            }
            break;

        // List products by company
        case 3:
            printf("Enter company name: ");
            scanf("%s", company);

            printf("\nProducts from company %s:\n", company);
            for (i = 0; i < count; i++) {
                if (strcmp(company, sup[i].company) == 0) {
                    printf("Product: %s, Quantity: %d, Price: %.2f\n",
                           sup[i].product,
                           sup[i].available_quantity,
                           sup[i].price);
                }
            }
            break;

        // Print total count
        case 4:
            printf("\nNo. of products available in the supermart: %d\n", count);
            break;

        case 5:
            exit(0);

        default:
            printf("Invalid choice, please try again.\n");
            break;
        }
    }

    return 0;
}

DESCRIPTION

This C program is a simple menu-driven Supermart Management System that stores and displays product details. It uses a structure called supermart to store the product name, company name, available quantity, and price. Multiple products are stored in an array of this structure.

The program allows the user to:

1. Add product information


2. Display all stored products


3. View products belonging to a specific company


4. Check the total number of products added



A while loop is used to continuously show the menu until the user chooses to exit. A switch statement handles the actions for each menu option. The program also uses strcmp() to compare company names when filtering products.

Overall, it is a basic inventory management program demonstrating structures, arrays, string handling, and menu-driven programming in C.
