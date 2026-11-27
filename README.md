```csharp
using System.Collections.Generic;
using System.Text;

public class Solution {
    private readonly string[] phoneMap = {
        "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"
    };

    public IList<string> LetterCombinations(string digits) {
        IList<string> result = new List<string>();
        if (string.IsNullOrEmpty(digits)) {
            return result;
        }

        Backtrack(digits, 0, new StringBuilder(), result);
        return result;
    }

    private void Backtrack(string digits, int index, StringBuilder current, IList<string> result) {
        if (index == digits.Length) {
            result.Add(current.ToString());
            return;
        }

        string letters = phoneMap[digits[index] - '0'];
        foreach (char letter in letters) {
            current.Append(letter);
            Backtrack(digits, index + 1, current, result);
            current.Length--;
        }
    }
}
