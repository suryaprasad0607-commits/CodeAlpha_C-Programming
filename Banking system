#include <stdio.h>
#include <stdlib.h>

struct Bank {
    int accountNumber;
    char name[50];
    float balance;
};

// Create a new bank account
void createAccount() {
    struct Bank b;
    FILE *fp;

    fp = fopen("bank.dat", "ab");

    if (fp == NULL) {
        printf("File opening error!\n");
        return;
    }

    printf("\nEnter Account Number: ");
    scanf("%d", &b.accountNumber);

    printf("Enter Account Holder Name: ");
    scanf(" %49[^\n]", b.name);

    printf("Enter Initial Deposit: ");
    scanf("%f", &b.balance);

    if (b.balance < 0) {
        printf("Invalid initial deposit!\n");
        fclose(fp);
        return;
    }

    fwrite(&b, sizeof(b), 1, fp);

    fclose(fp);

    printf("\nAccount Created Successfully!\n");
}

// Deposit money
void deposit() {
    struct Bank b;
    FILE *fp, *temp;
    int acc, found = 0;
    float amount;

    printf("\nEnter Account Number: ");
    scanf("%d", &acc);

    printf("Enter Deposit Amount: ");
    scanf("%f", &amount);

    if (amount <= 0) {
        printf("Invalid amount!\n");
        return;
    }

    fp = fopen("bank.dat", "rb");

    if (fp == NULL) {
        printf("No accounts found!\n");
        return;
    }

    temp = fopen("temp.dat", "wb");

    if (temp == NULL) {
        printf("File opening error!\n");
        fclose(fp);
        return;
    }

    while (fread(&b, sizeof(b), 1, fp) == 1) {
        if (b.accountNumber == acc) {
            b.balance += amount;
            found = 1;
            printf("Deposit Successful!\n");
            printf("New Balance: %.2f\n", b.balance);
        }

        fwrite(&b, sizeof(b), 1, temp);
    }

    fclose(fp);
    fclose(temp);

    remove("bank.dat");
    rename("temp.dat", "bank.dat");

    if (!found)
        printf("Account Not Found!\n");
}

// Withdraw money
void withdraw() {
    struct Bank b;
    FILE *fp, *temp;
    int acc, found = 0;
    float amount;

    printf("\nEnter Account Number: ");
    scanf("%d", &acc);

    printf("Enter Withdrawal Amount: ");
    scanf("%f", &amount);

    if (amount <= 0) {
        printf("Invalid amount!\n");
        return;
    }

    fp = fopen("bank.dat", "rb");

    if (fp == NULL) {
        printf("No accounts found!\n");
        return;
    }

    temp = fopen("temp.dat", "wb");

    if (temp == NULL) {
        printf("File opening error!\n");
        fclose(fp);
        return;
    }

    while (fread(&b, sizeof(b), 1, fp) == 1) {
        if (b.accountNumber == acc) {
            found = 1;

            if (b.balance >= amount) {
                b.balance -= amount;
                printf("Withdrawal Successful!\n");
                printf("Remaining Balance: %.2f\n",
                       b.balance);
            } else {
                printf("Insufficient Balance!\n");
            }
        }

        fwrite(&b, sizeof(b), 1, temp);
    }

    fclose(fp);
    fclose(temp);

    remove("bank.dat");
    rename("temp.dat", "bank.dat");

    if (!found)
        printf("Account Not Found!\n");
}

// Balance enquiry
void balanceEnquiry() {
    struct Bank b;
    FILE *fp;
    int acc, found = 0;

    printf("\nEnter Account Number: ");
    scanf("%d", &acc);

    fp = fopen("bank.dat", "rb");

    if (fp == NULL) {
        printf("No accounts found!\n");
        return;
    }

    while (fread(&b, sizeof(b), 1, fp) == 1) {
        if (b.accountNumber == acc) {
            printf("\nAccount Details\n");
            printf("Account Number: %d\n", b.accountNumber);
            printf("Account Holder: %s\n", b.name);
            printf("Available Balance: %.2f\n", b.balance);

            found = 1;
            break;
        }
    }

    fclose(fp);

    if (!found)
        printf("Account Not Found!\n");
}

// Main function
int main() {
    int choice;

    do {
        printf("\n===== BANKING MANAGEMENT SYSTEM =====\n");
        printf("1. Create Account\n");
        printf("2. Deposit Money\n");
        printf("3. Withdraw Money\n");
        printf("4. Balance Enquiry\n");
        printf("5. Exit\n");

        printf("\nEnter Your Choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                createAccount();
                break;

            case 2:
                deposit();
                break;

            case 3:
                withdraw();
                break;

            case 4:
                balanceEnquiry();
                break;

            case 5:
                printf("\nThank You for Using Our Bank!\n");
                break;

            default:
                printf("\nInvalid Choice! Try Again.\n");
        }

    } while (choice != 5);

    return 0;
}
