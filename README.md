# Project
//Record system
#include <stdio.h>
#define MAX_PATIENTS 100
typedef struct {
    int id;
    char name[50];
    int age;
    char disease[50];
} Patient;
void addPatient(Patient patients[], int *count);
void searchPatient(Patient patients[], int count);
void deletePatient(Patient patients[], int *count);
void displayAllPatients(Patient patients[], int count);
int  findPatientById(Patient patients[], int count, int id); 
int main() {
    Patient patients[MAX_PATIENTS];
    int count=0;
    int choice;
    do {
        printf("\n===== HOSPITAL PATIENT RECORD SYSTEM =====\n");
        printf("1. Add Patient\n");
        printf("2. Search Patient by ID\n");
        printf("3. Delete Patient by ID\n");
        printf("4. Display All Patients\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        switch (choice) {
            case 1: addPatient(patients, &count); break;
            case 2: searchPatient(patients, count); break;
            case 3: deletePatient(patients, &count); break;
            case 4: displayAllPatients(patients, count); break;
            case 5: printf("Exiting... Thank you!\n"); break;
            default: printf("Invalid choice! Try again.\n");
        }
    } while (choice != 5);
    return 0;
}
//Add new patient
void addPatient(Patient patients[], int *count) {
    if (*count >= MAX_PATIENTS) {
        printf("Storage full! Cannot add more patients.\n");
        return;
    }
    Patient newP;
    printf("Enter Patient ID: ");
    scanf("%d", &newP.id);
    printf("Enter Patient Name: ");
    scanf(" %49[^\n]", newP.name);  // Read until newline
    printf("Enter Patient Age: ");
    scanf("%d", &newP.age);
    printf("Enter Disease: ");
    scanf(" %49[^\n]", newP.disease);
    patients[*count] = newP;
    (*count)++;
    printf("Patient added successfully!\n");
}
//Find index by ID
int findPatientById(Patient patients[], int count, int id) {
    int i;
    for (i = 0; i < count; i++) {
        if (patients[i].id == id)
            return i;
    }
    return -1;
}
//Search patient by ID
void searchPatient(Patient patients[], int count) {
    if (count == 0) {
        printf("No patients available.\n");
        return;
    }
    int id;
    printf("Enter ID to search: ");
    scanf("%d", &id);
    int index = findPatientById(patients, count, id);
    if (index == -1)
        printf("No patient found with ID %d.\n", id);
	else {
        printf("\nPatient Found:\n");
        printf("ID      : %d\n", patients[index].id);
        printf("Name    : %s\n", patients[index].name);
        printf("Age     : %d\n", patients[index].age);
        printf("Disease : %s\n", patients[index].disease);
    }
}
//Delete patient by ID
void deletePatient(Patient patients[], int *count) {
    if (*count == 0) {
        printf("No patients to delete.\n");
        return;
    }
    int id;
    printf("Enter ID to delete: ");
    scanf("%d", &id);
    int index = findPatientById(patients, *count, id);
    if (index == -1)
        printf("Patient not found.\n");
	else {
        int i;
        for (i = index; i < *count - 1; i++)
            patients[i] = patients[i + 1];
        (*count)--;
        printf("Patient deleted successfully.\n");
    }
}
//Display all patients
void displayAllPatients(Patient patients[], int count) {
    if (count == 0) {
        printf("No patient records available.\n");
        return;
    }
    int i;
    printf("\n----- Patient List -----\n");
    for (i = 0; i < count; i++) {
        printf("Patient %d:\n", i + 1);
        printf("  ID      : %d\n", patients[i].id);
        printf("  Name    : %s\n", patients[i].name);
        printf("  Age     : %d\n", patients[i].age);
        printf("  Disease : %s\n", patients[i].disease);
        printf("-------------------------\n");
    }
}
