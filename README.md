# Daily Puzzles

A collection of logic, engineering, and mathematical challenges for daily revision and technical interview preparation.

| ID | CODE |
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
| 2 |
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
|
------------------------------------------------------------------------------------------------------------------------------------------
| 3 |
// combinations of words
#include<bits/stdc++.h>
using namespace std;

void combi(string s,int n)
{
    if(n==s.size())
    {
        cout <<s<<endl;
        return ;
    }
    for(int i=n;i<s.size();i++)
    {
        swap(s[i],s[n]);
        combi(s,n+1);
        swap(s[n],s[i]);
    }
}

int main()
{
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);
    int t=1;
    // cin >>t;
    while(t--)
    {
    string s;
    cin >>s;
    combi(s,0);
    }
    return 0;
} |
