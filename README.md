using System;
using System.Linq;

public class Program
{
    public static void Main()
    {
        Console.WriteLine("=================================================");
        Console.WriteLine("        C# Method Demonstration Program");
        Console.WriteLine("=================================================");

        DemonstrateMathUtility();
        Console.WriteLine("\n-------------------------------------------------");
        DemonstrateStringUtility();
        Console.WriteLine("\n-------------------------------------------------");
        DemonstrateParameterPassing();

        Console.WriteLine("\n=================================================");
        Console.WriteLine("Demonstrations Complete. Press any key to exit.");
        Console.ReadKey();
    }

    /// <summary>
    /// Prompts the user for a double value and handles invalid input.
    /// </summary>
    public static double PromptForDouble(string prompt)
    {
        double value;
        while (true)
        {
            Console.Write(prompt);
            if (double.TryParse(Console.ReadLine(), out value) && value >= 0)
            {
                return value;
            }
            Console.WriteLine("Invalid input. Please enter a valid non-negative number.");
        }
    }

    /// <summary>
    /// Prompts the user for an integer value and handles invalid input.
    /// </summary>
    public static int PromptForInteger(string prompt)
    {
        int value;
        while (true)
        {
            Console.Write(prompt);
            if (int.TryParse(Console.ReadLine(), out value))
            {
                return value;
            }
            Console.WriteLine("Invalid input. Please enter a whole number.");
        }
    }

    // Demonstrates static methods and method overloading
    public static void DemonstrateMathUtility()
    {
        Console.WriteLine("--- 1. Mathematical Utility (Static & Overloading) ---");
        
        // Test 1: Static Method
        double numToSquare = PromptForDouble("Enter a number to square (Static Method): ");
        double squared = MathUtility.Square(numToSquare);
        Console.WriteLine($"\tResult: {numToSquare} squared is {squared:F2}");

        // Test 2: Method Overloading (Circle Area)
        double radius = PromptForDouble("Enter radius for Circle Area (Overload 1): ");
        double areaCircle = MathUtility.CalculateArea(radius);
        Console.WriteLine($"\tResult: Area of circle is {areaCircle:F2}");

        // Test 3: Method Overloading (Rectangle Area)
        double width = PromptForDouble("Enter width for Rectangle Area (Overload 2): ");
        double height = PromptForDouble("Enter height for Rectangle Area (Overload 2): ");
        double areaRect = MathUtility.CalculateArea(width, height);
        Console.WriteLine($"\tResult: Area of rectangle is {areaRect:F2}");
    }

    // Demonstrates instance methods
    public static void DemonstrateStringUtility()
    {
        Console.WriteLine("--- 2. String Processing Utility (Instance Methods) ---");

        Console.Write("Enter a sentence or phrase to process: ");
        string inputString = Console.ReadLine();

        // Create an instance of the StringUtility class
        StringUtility processor = new StringUtility(inputString);

        // Test 1: Get Word Count
        Console.WriteLine($"\tOriginal String: \"{processor.OriginalString}\"");
        Console.WriteLine($"\tWord Count (Instance Method): {processor.GetWordCount()}");

        // Test 2: Reverse String
        Console.WriteLine($"\tReversed String (Instance Method): \"{processor.ReverseString()}\"");
        
        // Test 3: Contains Substring
        Console.Write("Enter a word to search for: ");
        string searchWord = Console.ReadLine();
        bool contains = processor.ContainsSubstring(searchWord);
        Console.WriteLine($"\tContains '{searchWord}'?: {contains}");
    }
    
    // Demonstrates ref and out parameters
    public static void DemonstrateParameterPassing()
    {
        Console.WriteLine("--- 3. Parameter Passing (ref & out) ---");

        // Test 1: Ref Parameter Demonstration
        int refValue = PromptForInteger("Enter an initial integer value for 'ref' test: ");
        Console.WriteLine($"\tInitial value BEFORE ModifyByRef: {refValue}");
        
        // The 'ref' keyword indicates that the original variable is being passed
        ParameterDemo.ModifyByRef(ref refValue);
        
        Console.WriteLine($"\tFinal value AFTER ModifyByRef: {refValue} (The original variable CHANGED!)");

        // Test 2: Out Parameter Demonstration
        int numerator = PromptForInteger("Enter the Numerator (e.g., 20): ");
        int divisor = PromptForInteger("Enter the Divisor (e.g., 4 or 0): ");
        
        // 'result' and 'remainder' don't need initialization; the method guarantees assignment
        if (ParameterDemo.TryDivide(numerator, divisor, out int result, out int remainder))
        {
            Console.WriteLine($"\tDivision Success (Out Parameters): {numerator} / {divisor} = {result}, Remainder: {remainder}");
        }
        else
        {
            Console.WriteLine("\tDivision Failed (Out Parameters): Cannot divide by zero.");
            // Note: Even though it failed, 'result' and 'remainder' were assigned 0 inside TryDivide
            Console.WriteLine($"\tResult variables assigned default values: Result={result}, Remainder={remainder}");
        }
    }
}

// 1. Mathematical utility library (Static Methods & Overloading)
public static class MathUtility
{
    // Static method: Simple calculation
    public static double Square(double number)
    {
        return number * number;
    }

    // Method Overloading: Version 1 (Circle Area)
    public static double CalculateArea(double radius)
    {
        return Math.PI * radius * radius;
    }

    // Method Overloading: Version 2 (Rectangle Area)
    public static double CalculateArea(double width, double height)
    {
        return width * height;
    }
}

// 2. String processing utility class (Instance Methods)
public class StringUtility
{
    // Instance Variable (State)
    public string OriginalString { get; private set; }

    // Constructor to set the instance state
    public StringUtility(string input)
    {
        this.OriginalString = input ?? string.Empty;
    }

    // Instance Method: Works with the object's state
    public int GetWordCount()
    {
        if (string.IsNullOrWhiteSpace(OriginalString))
        {
            return 0;
        }
        // Splits the string by common delimiters (space, period, comma, exclamation, question)
        return OriginalString.Split(new char[] { ' ', '.', ',', '!', '?' }, StringSplitOptions.RemoveEmptyEntries).Length;
    }

    // Instance Method: Returns a modified version of the instance state
    public string ReverseString()
    {
        char[] charArray = OriginalString.ToCharArray();
        Array.Reverse(charArray);
        return new string(charArray);
    }
    
    // Instance Method: Returns a boolean
    public bool ContainsSubstring(string substring)
    {
        if (string.IsNullOrEmpty(substring)) return false;
        return OriginalString.IndexOf(substring, StringComparison.OrdinalIgnoreCase) >= 0;
    }
}

// 3. Parameter Passing Demonstrations
public static class ParameterDemo
{
    // Method with ref parameter
    // Requires initialization before call. Changes here affect the original variable.
    public static void ModifyByRef(ref int number)
    {
        Console.WriteLine($"\tInside ModifyByRef, current value is: {number}");
        // Add 500 to the variable passed in by reference
        number += 500;
        Console.WriteLine($"\tInside ModifyByRef, new value is: {number}");
    }

    // Method with out parameters
    // Does NOT require initialization before call. MUST assign all out parameters.
    public static bool TryDivide(int numerator, int divisor, out int result, out int remainder)
    {
        if (divisor == 0)
        {
            // Must assign values even on failure
            result = 0;
            remainder = 0;
            return false;
        }

        result = numerator / divisor;
        remainder = numerator % divisor;
        return true;
    }
}
