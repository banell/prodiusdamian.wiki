/* PRODIUS DAMIAN - Esercizio - “media pesata”*/

#include <iostream>
#include <cmath>

using namespace std;

int main()

{ 
	int v1, v2, v3;
	int	cfu1, cfu2, cfu3;
	float ris;
	cout << "Ciao, \n Sono Kimi, sono stato inventato per calcolare la tua MEDIA pesata rispetto ai CFU \n RICORDO: 1.Io accetto solo voti tra 18 e 30 \n 2.Il voto non puo' essere negativo  " << endl;

	    
		cout << "Inserire il primo voto(tra 18 e 30): ";
		cin >> v1;
	     cout << "Inserire i CFU del corso: ";
		cin >> cfu1;
         cout << "Inserire il secondo voto(tra 18 e 30): ";
		cin >> v2;
		cout << "Inserire i CFU del corso: ";
		cin >> cfu2;
		cout << "Inserire il terzo voto(tra 18 e 30): ";
		cin >> v3;
		cout << "Inserire i CFU del corso: ";
		cin >> cfu3;

		if (v1 < 18 || v1 > 30) cout << "Il primo voto non e' valido";
		else if (v2 < 18 || v2 > 30) cout << "Il secondo voto non e' valido";
		else if (v3 < 18 || v3 > 30) cout << "Il terzo voto non e' valido";
		else ris = (v1 * cfu1 + v2 * cfu2 + v3 * cfu3) / (cfu1 + cfu2 + cfu3);
		cout << "La tua media pesata e': " << ris << endl;


			system("pause");
	return 0;
