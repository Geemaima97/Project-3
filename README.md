# Project-3
#include <iostream>
#include <memory>
using namespace std;

class Sheep {
   public:
      Sheep();
      ~Sheep();
      void SetMemberValues(int ageInput, int weightInput);
      void Print();
   private:
      int age;
      int weight;
};

Sheep::Sheep() {
   age = 0;
   weight = 0;
}

Sheep::~Sheep() {
   cout << "Destructor called on Sheep (" << age << ", " << weight << ")" << endl;
}

void Sheep::SetMemberValues(int ageInput, int weightInput) {
   age = ageInput;
   weight = weightInput;
}

void Sheep::Print() {
   cout << "Sheep's age: " << age << endl;
   cout << "Sheep's weight: " << weight << endl;
}

void RunSheep(int ageInput, int weightInput) {

   /* Your code goes here */

   sheep1->SetMemberValues(ageInput, weightInput);
   sheep1->Print();
}

int main() {
   int ageIn;
   int weightIn;

   cin >> ageIn;
   cin >> weightIn;

   RunSheep(ageIn, weightIn);

   return 0;
}
