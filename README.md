# Clase-7
### Problema 1
``` cpp
#include <iostream>
#include <string>
using namespace std;

class Animal {
protected: 
string nombre;
int edad;
public:
    Animal(string n, int e){
        nombre = n;
        edad = e;
    }
    string getnombre(){
        return nombre;
    }
    int getedad(){
        return edad;
    }
    void hacerSonido() {
        cout << "El animal hace un sonido" << endl;
    }
};

class Perro : public Animal {
private:
string raza;
public:
    Perro(string n, int e, string r):Animal(n, e){
        raza = r;
    }
    string getraza(){
        return raza;
    }
};

class Gato : public Animal {
private: 
string color;
public:
    Gato (string n, int e, string c):Animal(n, e){
        color = c;
    }
    string getcolor(){
        return color;
    }
};
void presentar(Gato& g){
        cout<<"Nombre del animal: "<<g.getnombre()<<endl;
        cout<<"Edad: "<<g.getedad()<<endl;
        cout <<"Color: "<<g.getcolor()<<endl;
        cout << "El gato maulla" << endl;
    }
   void presentar(Perro& p){
        cout<<"Nombre del animal: "<<p.getnombre()<<endl;
        cout<<"Edad: "<<p.getedad()<<endl;
        cout <<"Raza: "<< p.getraza()<<endl;
        cout << "El perro ladra" << endl;
    }

int main() {
    Perro perro1("Toby", 5, "Labrador");
    Gato gato1("Michi", 3, "Gris");

    presentar(perro1);
    presentar(gato1);

    return 0;
}
```
