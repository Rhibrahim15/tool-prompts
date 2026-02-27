1. 1: User Query Prompt

    - Prompt:

        Ask the user for their weather question.

        Simulated User Input:

        What’s the temperature in Paris?


2. Simulate Weather API Call

    - Prompt:

        Simulate a weather API response for Paris.
        Return the result in valid JSON using this schema:

        {
        "location": "string",
        "temperature_celsius": number,
        "condition": "string"
        }

        Do not include extra text.

    - Simulated API Output:

        {
        "location": "Paris",
        "temperature_celsius": 18,
        "condition": "Cloudy"
        }

        Now the agent has structured data.


3. Format Final Response for User

    - Prompt:

        Using the following JSON data, generate a natural response to the user’s question.

        {
        "location": "Paris",
        "temperature_celsius": 18,
        "condition": "Cloudy"
        }

    - Final User-Friendly Output:

        The current temperature in Paris is 18°C, and the weather is cloudy.


4.  Full Chained Process Summary

        1. User asks a question.

        2. Agent extracts intent and parameters (weather + Paris).

        3. Agent calls simulated weather API.

        4. API returns structured JSON.

        5. Agent converts JSON into human-readable response.


   - What Changes If Not Chained?

    - Without chaining:

        * The model would just answer directly.

        * No structured intermediate step.

        * No tool simulation.

        * Harder to debug or scale.

    - Chaining makes:

        * Logic modular

        * System design clearer

        * Output easier to control