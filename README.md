#include<iostream>
#include<fstream>
using namespace std;
int main()
{

ifstream file("gfy.txt",ios::in);
string s;
file>>s;
cout<<"thse string read"<<s<<endl;
return 0;
}
