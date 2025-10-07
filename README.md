#include <iostream>
using namespace std;

int main() {
	int N, N1, N2, N3, Suma;

	cout << "Ingrese un Digito (0-9): ";
	cin >> N;

	N1 = N;
	N2 = N * 100 + N;
	N3 = N * 100 + N * 10 + N;

	Suma = N1 + N2 + N3;

	cout << "Los Numeros Generados son: " << N1 << ", " << N2 << ", " << N3 << endl;
	cout << "La Suma de Ellos es: " << Suma << endl;

	return 0;
}
