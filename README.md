//calculate no ways for taking n steps if you are allowed to move 1 or 2 step at a time
#include <iostream>
using namespace std;
class Solution
{
private:
    int n, count=0, climb;

public:
    void input() 
    {
        cout << "no of steps of stairs" << endl;
        cin >> n;
    }
    void display() 
    { 
        cout << "no of ways " << count;
        
    }
    void climbstairs()
    {
    while(n!=0)
    {
            cout << "choose no steps you climb"<<endl;
            cin >> climb;
            if (climb == 1)
            {
                n=n-1;
                count++;
            }
            else if(climb == 2)
             {
                n=n-2;
                count++;
            }
            else
            {
                cout<<"choose again no of steps you climb"<<endl;
            }
        
         }
    }
};
int main()
{
    Solution s;
    s.input();
    s.climbstairs();
    s.display();
    return 0;
}
