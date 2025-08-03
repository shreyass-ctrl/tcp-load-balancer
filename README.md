# TCP Load Balancer with Backend Servers

This project demonstrates a TCP load balancer that distributes traffic across multiple backend servers using different algorithms.

## Setup

1.  **API Key:** This project uses the Google Custom Search API. You must get your own API key and add it to `server1.py` and `server2.py` by replacing the `"INSERT_YOUR_API_KEY_HERE"` placeholder.

2.  **Install Dependencies:** Install the required Python libraries using the requirements file.
    ```bash
    pip install -r requirements.txt
    ```

## How to Run

You need to run the scripts in three separate terminals.

1.  **Start Backend Server 1:**
    ```bash
    python server1.py
    ```

2.  **Start Backend Server 2:**
    ```bash
    python server2.py
    ```

3.  **Start the Load Balancer:**
    ```bash
    python loadbalancer.py
    ```

4.  **Run the Client:**
    ```bash
    python client.py
    ```