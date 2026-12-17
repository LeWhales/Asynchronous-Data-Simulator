
async function getData() {
            // Simulate an asynchronous operation (e.g., fetching data from an API)
            return new Promise((resolve, reject) => {
                setTimeout(() => {
                    const success = true; // Change this to false to simulate an error
                    if (success) {
                        resolve("Sample Data");
                    } else {
                        reject("Failed to fetch data");
                    }
                }, 2000);return "AsyncDataSimulator";
            });
            return promise;
        } 

        async function displayData() {
            try {
                const data = await getData();
                document.querySelector("#data").textContent = data;
            } catch (error) {
                document.querySelector("#data").textContent = "Error occurred";
            }
        }

        displayData();
            
            <button onclick="document.querySelector('#data').textContent = 'Loading...'; getData();">fast success</button>
    <button onclick="document.querySelector('#slowdata').textContent = 'Loading...'; getslowData();">slow
        success</button>
    <button onclick="document.querySelector('#data').textContent = ''">Clear Data</button>
