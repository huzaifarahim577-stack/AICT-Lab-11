# AICT-Lab-11
Marksheet Caluculator in C++


#include <iostream>
using namespace std; 
int main() {
	
	float urdu, eng, maths;
	float percentage, obtainedMarks;
	
	
	cout << "How much marks did you get in English:  ";
	cin >> eng;
	
	cout << "How much marks did you get in Maths:  ";
	cin >> maths;
	
	cout << "How much marks did you get in Urdu:  ";
	cin >> urdu;
	
	
	cout << "English Marks:  " << eng << endl;
	cout << "Maths Marks:  " << maths << endl;
	cout << "Urdu Marks:  " << urdu << endl;
	
	obtainedMarks= eng+urdu+maths;
	percentage= (obtainedMarks/300)*100;

	cout<< "Obtained Marks:  " << obtainedMarks << endl;
	cout<< "Percentage:  " << percentage << "%" << endl;
	
	if (percentage>= 80) {
		cout<< "Garde= A+";
	}
	
	else if (percentage>= 70){
	cout<< "Garde= B";	
	}
	
	else if (percentage>= 60){
	cout<< "Garde= C";	
	}
	
	else {
	cout << "Grade= F";	
	}
	
	return 0;
}
