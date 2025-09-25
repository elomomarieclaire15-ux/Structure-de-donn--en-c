# Structure-de-donn--en-c

#include <stdio.h>
#include <stdlib.h>

#define MAX 10

// 1. Somme de matrices
void sommeMatrices(int A[][MAX], int B[][MAX], int C[][MAX], int lignes, int colonnes) {
    for(int i = 0; i < lignes; i++) {
        for(int j = 0; j < colonnes; j++) {
            C[i][j] = A[i][j] + B[i][j];
        }
    }
}

// 2. Produit de matrices
void produitMatrices(int A[][MAX], int B[][MAX], int C[][MAX], 
                    int lignesA, int colonnesA, int colonnesB) {
    for(int i = 0; i < lignesA; i++) {
        for(int j = 0; j < colonnesB; j++) {
            C[i][j] = 0;
            for(int k = 0; k < colonnesA; k++) {
                C[i][j] += A[i][k] * B[k][j];
            }
        }
    }
}

// 3. Recherche séquentielle
int rechercheSequentielle(int tableau[], int taille, int valeur) {
    for(int i = 0; i < taille; i++) {
        if(tableau[i] == valeur) return i;
    }
    return -1;
}

// 4. Multiplication par addition
int multiplicationAddition(int a, int b) {
    if(a <= 0 || b <= 0) return 0;
    int resultat = 0;
    for(int i = 0; i < b; i++) resultat += a;
    return resultat;
}

// 5. Test tableau trié
int estTableauTrie(int tableau[], int taille) {
    for(int i = 0; i < taille - 1; i++) {
        if(tableau[i] > tableau[i + 1]) return 0;
    }
    return 1;
}

// 6. Médiane
void trierTableau(int tableau[], int taille) {
    for(int i = 0; i < taille - 1; i++) {
        for(int j = 0; j < taille - i - 1; j++) {
            if(tableau[j] > tableau[j + 1]) {
                int temp = tableau[j];
                tableau[j] = tableau[j + 1];
                tableau[j + 1] = temp;
            }
        }
    }
}

float mediane(int tableau[], int taille) {
    int copie[taille];
    for(int i = 0; i < taille; i++) copie[i] = tableau[i];
    trierTableau(copie, taille);
    if(taille % 2 == 1) return (float)copie[taille / 2];
    else return (copie[taille/2 - 1] + copie[taille/2]) / 2.0;
}

// 7. Inverser tableau
void inverserTableau(int tableau[], int taille) {
    int debut = 0, fin = taille - 1;
    while(debut < fin) {
        int temp = tableau[debut];
        tableau[debut] = tableau[fin];
        tableau[fin] = temp;
        debut++; fin--;
    }
}

// 8. Produit vectoriel
void produitVectoriel(int v1[3], int v2[3], int resultat[3]) {
    resultat[0] = v1[1]*v2[2] - v1[2]*v2[1];
    resultat[1] = v1[2]*v2[0] - v1[0]*v2[2];
    resultat[2] = v1[0]*v2[1] - v1[1]*v2[0];
}

// 9. Produit vecteur × matrice
void produitVecteurMatrice(int vecteur[], int matrice[][MAX], int resultat[], 
                          int tailleVecteur, int colonnesMatrice) {
    for(int j = 0; j < colonnesMatrice; j++) {
        resultat[j] = 0;
        for(int i = 0; i < tailleVecteur; i++) {
            resultat[j] += vecteur[i] * matrice[i][j];
        }
    }
}

// Affichage
void afficherMatrice(int M[][MAX], int lignes, int colonnes) {
    for(int i = 0; i < lignes; i++) {
        for(int j = 0; j < colonnes; j++) printf("%d\t", M[i][j]);
        printf("\n");
    }
}

void afficherTableau(int tableau[], int taille) {
    for(int i = 0; i < taille; i++) printf("%d ", tableau[i]);
    printf("\n");
}

// Programme principal
int main() {
    printf("=== EXERCICES STRUCTURES DE DONNEES ===\n\n");
    
    // Test 1
    printf("1. SOMME MATRICES:\n");
    int A[][MAX] = {{1,2,3},{4,5,6}};
    int B[][MAX] = {{6,5,4},{3,2,1}};
    int C[MAX][MAX];
    sommeMatrices(A, B, C, 2, 3);
    afficherMatrice(C, 2, 3);
    
    // Test 2
    printf("\n2. PRODUIT MATRICES:\n");
    int M1[][MAX] = {{1,2},{3,4}};
    int M2[][MAX] = {{5,6},{7,8}};
    int M3[MAX][MAX];
    produitMatrices(M1, M2, M3, 2, 2, 2);
    afficherMatrice(M3, 2, 2);
    
    // Test 3
    printf("\n3. RECHERCHE SEQUENTIELLE:\n");
    int tab[] = {3,7,2,9,5,7,1};
    printf("Position de 7: %d\n", rechercheSequentielle(tab, 7, 7));
    
    // Test 4
    printf("\n4. MULTIPLICATION ADDITION:\n");
    printf("4 x 5 = %d\n", multiplicationAddition(4, 5));
    
    // Test 5
    printf("\n5. TEST TRIE:\n");
    printf("Tableau trié? %s\n", estTableauTrie(tab, 7) ? "Oui" : "Non");
    
    // Test 6
    printf("\n6. MEDIANE:\n");
    printf("Mediane: %.2f\n", mediane(tab, 7));
    
    // Test 7
    printf("\n7. INVERSION:\n");
    int tabInv[] = {1,2,3,4,5};
    inverserTableau(tabInv, 5);
    afficherTableau(tabInv, 5);
    
    // Test 8
    printf("\n8. PRODUIT VECTORIEL:\n");
    int v1[3] = {1,2,3}, v2[3] = {4,5,6}, v3[3];
    produitVectoriel(v1, v2, v3);
    printf("Resultat: (%d, %d, %d)\n", v3[0], v3[1], v3[2]);
    
    // Test 9
    printf("\n9. VECTEUR x MATRICE:\n");
    int vec[] = {1,2,3};
    int mat[][MAX] = {{1,2},{3,4},{5,6}};
    int res[2];
    produitVecteurMatrice(vec, mat, res, 3, 2);
    printf("Resultat: (%d, %d)\n", res[0], res[1]);
    
    printf("\n=== FIN ===\n");
    return 0;
}
