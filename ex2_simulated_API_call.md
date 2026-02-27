1. Basic Simulation Prompt
Prompt:

    Simulate a weather API response for Paris today.
    Return the result in valid JSON format using this schema:

    {
    "location": "string",
    "temperature_celsius": number,
    "condition": "string"
    }
    Do not include explanations outside the JSON.


2. 

- Sample Model Output:
        {
        "location": "Paris",
        "temperature_celsius": 18,
        "condition": "Cloudy"
        }

3. 
 * Test With Another City
    Prompt:

        Simulate a weather API response for Lagos today.
        Return the result in valid JSON format using this schema:

        {
        "location": "string",
        "temperature_celsius": number,
        "condition": "string"
        }

        Do not include explanations outside the JSON.

        Sample Output:
        {
        "location": "Lagos",
        "temperature_celsius": 31,
        "condition": "Partly Cloudy"
        }

 * Test With Another City
    Prompt:

        Simulate a weather API response for Tokyo today.
        Return the result in valid JSON format using this schema:

        {
        "location": "string",
        "temperature_celsius": number,
        "condition": "string"
        }

        Do not include explanations outside the JSON.

        Sample Output:
        {
        "location": "Tokyo",
        "temperature_celsius": 22,
        "condition": "Rainy"
        }



- Comparison:

        Across Paris, Lagos, and Tokyo, the structure stays exactly the same, andField names do not change. Data types also remain correct no extra explanation text appears,v only values change.
        This shows the prompt successfully mimics a consistent API response.
