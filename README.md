| :--- | :--- |
| 1 |
#include<bits/stdc++.h>
using namespace std;

int power(int x,int n)
{
    if(x==1)
    {
        return n;
    }
    return n*power(x-1,n);
}

void solve()
{
    int x,n;
    cin >>x>>n;

}

int main()
{
    int t=1;
    // cin >>t;
    while(t--)
    {
        solve();
    }
    return 0;
}|
-------------------------------------------------------------------------------------------------------------------------------------------
// reverse a string 
#include<bits/stdc++.h>
using namespace std;

void reverse(string s,int index =0)
{
    if(index == s.size())
    {
        return ;
    }
    reverse(s,index+1);
    cout <<s[index];
}

void solve()
{
    string s;
    cin >>s;
    reverse(s);
}

int main()
{
    int t=1;
    // cin >>t;
    while(t--)
    {
        solve();
    }
    return 0;
}
