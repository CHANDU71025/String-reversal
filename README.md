#include <iostream>
#include <string>
#include <algorithm> // for reverse()

using namespace std;

int main() {
    string str;

    cout << "Enter a string: ";
    getline(cin, str); // read full line including spaces

    // Method 1: Using built-in reverse function
    string rev = str;
    reverse(rev.begin(), rev.end());

    cout << "Reversed string (method 1): " << rev << endl;

    // Method 2: Manual reversal
    string manualRev = "";
    for (int i = str.length() - 1; i >= 0; i--) {
        manualRev += str[i];
    }

    cout << "Reversed string (method 2): " << manualRev << endl;

    return 0;
}
