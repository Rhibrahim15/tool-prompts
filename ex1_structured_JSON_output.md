1. Unstructured Prompt

   - Prompt:

     List three cities in Nigeria with their populations.

   - Model Output (Unstructured):

        Here are three cities in Nigeria and their populations:

        Kano – Approximately 14 million

        Lagos – Around 12 million

        Abuja – About 3 million


2. Structured JSON Prompt

   - Improved Prompt:

        List three cities in Nigeria with their populations.
        Return the result in valid JSON format as an array of objects using this structure:

        [{"city": string, "population": number}]

        Do not include explanations or extra text outside the JSON.


  - Model Output (Structured):
        [
        {"city": "Kano", "population": 14000000},
        {"city": "Lagos", "population": 12000000},
        {"city": "Abuja", "population": 3000000}
        ]


3. Test With Different Input


 - New Prompt:

        List three cities in France with their populations.
        Return the result in valid JSON format as an array of objects using this structure:

        [{"city": string, "population": number}]

        Do not include explanations outside the JSON.

        Model Output:
        [
        {"city": "Paris", "population": 2161000},
        {"city": "Marseille", "population": 870000},
        {"city": "Lyon", "population": 520000}
        ]


 - New Prompt:

        List three cities in Japan with their populations.
        Return the result in valid JSON format as an array of objects using this structure:

        [{"city": string, "population": number}]

        Do not include explanations outside the JSON.

    Model Output:
        [
        {"city": "Tokyo", "population": 13960000},
        {"city": "Yokohama", "population": 3770000},
        {"city": "Osaka", "population": 2750000}
        ]

- Validation:

        Across all examples:

        Output is valid JSON.

        Structure remains consistent.

        Field names do not change.

        Population is numeric (not text).

        No extra explanation text appears.

        This makes the output machine-readable, easy to parse, and suitable for APIs or automation.


- Comparison

        Unstructured prompt is human-friendly but inconsistent format, it is not reliable for systems.

        Structured JSON prompt is consistent structure, machine-readable, no extra commentary and suitable for programming and data pipelines.