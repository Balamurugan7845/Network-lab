# Computer Networks Laboratory – Java Programs

A collection of seven Computer Networks laboratory experiments implemented in Java. Each experiment includes its aim, algorithm, source code, sample output, execution procedure, and result.

## Table of Contents

1. [Requirements and Setup](#requirements-and-setup)
2. [Experiment 1 – ARP Server and Client](#experiment-1--arp-server-and-client)
3. [Experiment 2 – PING](#experiment-2--ping)
4. [Experiment 3 – CRC](#experiment-3--crc-cyclic-redundancy-check)
5. [Experiment 4 – Hamming Code](#experiment-4--hamming-code)
6. [Experiment 5 – TRACERT](#experiment-5--tracert)
7. [Experiment 6 – UDP Server and Client](#experiment-6--udp-server-and-client)
8. [Experiment 7 – TCP Echo Server and Client](#experiment-7--tcp-echo-server-and-client)
9. [Quick Reference](#quick-reference)
10. [Important Notes](#important-notes)

---

## Requirements and Setup

### Software requirements

- Java Development Kit (JDK)
- Windows Command Prompt, PowerShell, or another terminal
- A text editor or Java IDE (VS Code, IntelliJ IDEA, Eclipse, etc.)
- Two terminal windows for client-server experiments

### Verify Java installation

```bash
java -version
javac -version
```

Both commands should display the installed Java version. If `javac` is not recognized, install a JDK and configure its `bin` directory in the system `PATH`.

### General execution procedure

1. Create a folder for the experiment.
2. Create the Java source file using the exact filename shown below.
3. Copy the corresponding program into the file.
4. Open a terminal in that folder.
5. Compile the source using `javac FileName.java`.
6. Run the compiled class using `java ClassName`.
7. For client-server programs, start the server first and run the client in a second terminal.

---

# Experiment 1 – ARP Server and Client

## Aim

To implement Address Resolution Protocol (ARP) using Java UDP socket programming to obtain a MAC address for a given IP address.

## Concept

ARP is used in an IPv4 local network to map an IP address to a link-layer address (MAC address). In this lab example, the client sends an IP address to the server using UDP. The server replies with a sample MAC address.

## Algorithm

### Server algorithm

1. Import the `java.net` package.
2. Create a `DatagramSocket` using port number `5000`.
3. Display that the ARP server is running.
4. Create a byte array to store the incoming data.
5. Create a `DatagramPacket` using the byte array.
6. Receive the packet from the client using `receive()`.
7. Convert the received bytes into an IP address string.
8. Display the received IP address.
9. Store the sample MAC address `00:1A:2B:3C:4D:5E` in a byte array.
10. Send the MAC address to the client's IP address and port.
11. Close the DatagramSocket.

### Client algorithm

1. Import the `java.net` and `java.util` packages.
2. Create a `DatagramSocket`.
3. Create a `Scanner` to read input from the user.
4. Read the IP address.
5. Convert the IP address string into bytes.
6. Send the bytes to `localhost` on port `5000`.
7. Create a byte array and a `DatagramPacket` to receive the response.
8. Receive the response from the server.
9. Convert and display the received MAC address.
10. Close the socket and scanner.

## Source code

### `Server.java`

```java
import java.net.*;

class Server {
    public static void main(String args[]) throws Exception {
        DatagramSocket ds = new DatagramSocket(5000);
        System.out.println("ARP Server is running...");

        byte b[] = new byte[100];
        DatagramPacket dp = new DatagramPacket(b, b.length);

        ds.receive(dp);

        String ip = new String(b, 0, dp.getLength());
        System.out.println("Received IP Address: " + ip);

        byte r[] = "00:1A:2B:3C:4D:5E".getBytes();

        ds.send(new DatagramPacket(r, r.length, dp.getAddress(), dp.getPort()));

        System.out.println("MAC Address sent: 00:1A:2B:3C:4D:5E");

        ds.close();
        System.out.println("ARP Server closed.");
    }
}
```

### `Client.java`

```java
import java.net.*;
import java.util.*;

class Client {
    public static void main(String args[]) throws Exception {
        DatagramSocket ds = new DatagramSocket();
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter IP address: ");
        String ip = sc.nextLine();

        byte b[] = ip.getBytes();

        ds.send(new DatagramPacket(b, b.length,
            InetAddress.getByName("localhost"), 5000));

        byte r[] = new byte[100];
        DatagramPacket dp = new DatagramPacket(r, r.length);

        ds.receive(dp);

        System.out.println("MAC Address: " +
            new String(r, 0, dp.getLength()));

        ds.close();
        sc.close();
    }
}
```

## Sample output

**Server terminal**

```text
ARP Server is running...
Received IP Address: 192.168.1.1
MAC Address sent: 00:1A:2B:3C:4D:5E
ARP Server closed.
```

**Client terminal**

```text
Enter IP address: 192.168.1.1
MAC Address: 00:1A:2B:3C:4D:5E
```

## Execution

Open two terminals in the folder containing `Server.java` and `Client.java`.

**Terminal 1 – start server**

```bash
javac Server.java
java Server
```

**Terminal 2 – run client**

```bash
javac Client.java
java Client
```

Run the server before the client.

## Result

Thus, the ARP server and client program was executed successfully using Java UDP socket programming.

---

# Experiment 2 – PING

## Aim

To implement the PING operation using Java to check whether a given IP address or domain name is reachable.

## Concept

PING is a network diagnostic operation used to test whether a destination host can be reached. The supplied Java program resolves the hostname using `InetAddress.getByName()` and checks reachability using `InetAddress.isReachable()`.

## Algorithm

1. Import the `java.net` and `java.util` packages.
2. Create a `Scanner` object to read user input.
3. Ask the user to enter an IP address or domain name.
4. Read the hostname.
5. Resolve the hostname into an `InetAddress` object.
6. Call `isReachable(5000)` to check reachability within the specified timeout.
7. If the host is reachable, display `<host> is Reachable`.
8. Otherwise, display `<host> is Not Reachable`.
9. Close the scanner.

## Source code – `Ping.java`

```java
import java.net.*;
import java.util.*;

class Ping {
    public static void main(String args[]) throws Exception {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter IP address / domain name: ");
        String host = sc.nextLine();

        InetAddress ip = InetAddress.getByName(host);

        if(ip.isReachable(5000))
            System.out.println(host + " is Reachable");
        else
            System.out.println(host + " is Not Reachable");

        sc.close();
    }
}
```

## Sample output – reachable host

```text
Enter IP address/domain name : google.com
google.com is Reachable
```

## Sample output – unreachable address

```text
Enter IP address / domain name : 192.0.2.1
192.0.2.1 is Not Reachable
```

## Execution

```bash
javac Ping.java
java Ping
```

Enter a domain name or IP address when prompted.

## Result

Thus, the PING program was executed successfully to check the reachability of a given IP address or domain name.

---

# Experiment 3 – CRC (Cyclic Redundancy Check)

## Aim

To implement Cyclic Redundancy Check (CRC) using Java to detect errors in data transmission.

## Concept

CRC is an error-detection technique used in data communication. The sender performs modulo-2 division using a generator/divisor bit sequence. The remainder is appended to the original data. The receiver performs the same division on the received code. A non-zero remainder indicates an error according to this implementation.

## Algorithm

1. Import the `java.util` package.
2. Create a `Scanner` object.
3. Read the number of data bits, `n`.
4. Create arrays for data bits, divisor bits, and received bits.
5. Read the data bits and store them in the data array.
6. Read the number of divisor bits, `m`.
7. Read the divisor bits.
8. Display the data bits with `m - 1` zeros appended.
9. Perform modulo-2 division:
   - Check each data position.
   - If the current bit is `1`, XOR the corresponding divisor bits with the data array.
10. Display the CRC code by combining the original data bits with the calculated remainder.
11. Read the received CRC code of `n + m - 1` bits.
12. Perform modulo-2 division on the received code using the same divisor.
13. Check the remainder bits.
14. If all remainder bits are zero, display `No Error`.
15. Otherwise, display `Error Detected`.
16. Close the scanner.

## Source code – `CRC.java`

```java
import java.util.*;

class CRC {
    public static void main(String args[]) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the number of data bits: ");
        int n = sc.nextInt();

        int d[] = new int[n + 100], g[] = new int[100], a[] = new int[n + 100];

        System.out.println("Enter the data bits:");
        for(int i = 0; i < n; i++)
            d[i] = a[i] = sc.nextInt();

        System.out.print("Enter the number of divisor bits: ");
        int m = sc.nextInt();

        System.out.println("Enter the divisor bits:");
        for(int i = 0; i < m; i++)
            g[i] = sc.nextInt();

        System.out.print("Data bits after appending 0's: ");
        for(int i = 0; i < n + m - 1; i++)
            System.out.print(i < n ? d[i] : 0);

        for(int i = 0; i < n; i++)
            if(d[i] == 1)
                for(int j = 0; j < m; j++)
                    d[i + j] ^= g[j];

        System.out.print("\nCRC code: ");

        for(int i = 0; i < n; i++)
            System.out.print(a[i]);

        for(int i = n; i < n + m - 1; i++)
            System.out.print(d[i]);

        System.out.println("\nEnter CRC code of " + (n + m - 1) + " bits:");

        for(int i = 0; i < n + m - 1; i++)
            a[i] = sc.nextInt();

        for(int i = 0; i < n; i++)
            if(a[i] == 1)
                for(int j = 0; j < m; j++)
                    a[i + j] ^= g[j];

        boolean error = false;

        for(int i = n; i < n + m - 1; i++)
            if(a[i] != 0)
                error = true;

        System.out.println(error ? "Error Detected" : "No Error");
        sc.close();
    }
}
```

## Sample output 1 – No Error

```text
Enter the number of data bits: 4
Enter the data bits:
1
1
0
1
Enter the number of divisor bits: 4
Enter the divisor bits:
1
0
1
1
Data bits after appending 0's: 1101000
CRC code: 1101001
Enter CRC code of 7 bits:
1
1
0
1
0
0
1
No Error
```

## Sample output 2 – Error Detected

```text
Enter the number of data bits: 4
Enter the data bits:
1
1
0
1
Enter the number of divisor bits: 4
Enter the divisor bits:
1
0
1
1
Data bits after appending 0's: 1101000
CRC code: 1101001
Enter CRC code of 7 bits:
1
1
0
1
1
0
1
Error Detected
```

## Execution

```bash
javac CRC.java
java CRC
```

Use the same divisor for generating and checking the CRC code.

## Result

Thus, the CRC program was executed successfully to generate CRC codes and detect errors in data transmission.

---

# Experiment 4 – Hamming Code

## Aim

To implement Hamming Code using Java to detect and correct single-bit errors during data transmission.

## Concept

Hamming Code adds parity bits to data bits. In this seven-bit implementation, data bits are placed at positions 3, 5, 6, and 7, while parity bits are placed at positions 1, 2, and 4. The receiver calculates a syndrome to identify a single-bit error.

## Algorithm

1. Import the `java.util` package.
2. Create a `Scanner` object.
3. Create an integer array of size 8; index 0 is unused.
4. Read four data bits.
5. Store the data bits at positions 3, 5, 6, and 7.
6. Calculate parity bit at position 1:
   `a[1] = a[3] ^ a[5] ^ a[7]`.
7. Calculate parity bit at position 2:
   `a[2] = a[3] ^ a[6] ^ a[7]`.
8. Calculate parity bit at position 4:
   `a[4] = a[5] ^ a[6] ^ a[7]`.
9. Display the seven-bit Hamming code.
10. Read the seven-bit received code.
11. Calculate parity-check values `p1`, `p2`, and `p4` using XOR.
12. Calculate the error position:
    `e = p1 + (p2 * 2) + (p4 * 4)`.
13. If `e` is zero, display `No Error`.
14. Otherwise, display the error position and flip that bit.
15. Display the recovered code.
16. Close the scanner.

## Source code – `Hamming.java`

```java
import java.util.*;

class Hamming {
    public static void main(String args[]) {
        Scanner sc = new Scanner(System.in);

        int a[] = new int[8];

        System.out.print("Enter data bits: ");
        a[3] = sc.nextInt();
        a[5] = sc.nextInt();
        a[6] = sc.nextInt();
        a[7] = sc.nextInt();

        a[1] = a[3] ^ a[5] ^ a[7];
        a[2] = a[3] ^ a[6] ^ a[7];
        a[4] = a[5] ^ a[6] ^ a[7];

        System.out.print("Hamming code: ");
        for(int i = 1; i <= 7; i++)
            System.out.print(a[i]);

        System.out.println("\nEnter received code:");
        for(int i = 1; i <= 7; i++)
            a[i] = sc.nextInt();

        int p1 = a[1] ^ a[3] ^ a[5] ^ a[7];
        int p2 = a[2] ^ a[3] ^ a[6] ^ a[7];
        int p4 = a[4] ^ a[5] ^ a[6] ^ a[7];

        int e = p1 + (p2 * 2) + (p4 * 4);

        if(e == 0)
            System.out.println("No Error");
        else {
            System.out.println("Error at position: " + e);
            a[e] = 1 - a[e];
        }

        System.out.print("Recovered code: ");
        for(int i = 1; i <= 7; i++)
            System.out.print(a[i]);

        sc.close();
    }
}
```

## Sample output 1 – No Error

```text
Enter data bits: 1 0 1 1
Hamming code: 0110011
Enter received code:
0110011
No Error
Recovered code: 0110011
```

## Sample output 2 – Error Correction

```text
Enter data bits: 1 0 1 1
Hamming code: 0110011
Enter received code:
0110111
Error at position: 5
Recovered code: 0110011
```

## Execution

```bash
javac Hamming.java
java Hamming
```

Enter four data bits, followed by the seven-bit received code. Enter the received code as seven separate integers or as seven whitespace-separated values.

## Result

Thus, the Hamming Code program was executed successfully to detect and correct single-bit errors in transmitted data.

---

# Experiment 5 – TRACERT

## Aim

To implement the TRACERT command using Java to trace the route taken by packets from the source to the destination.

## Concept

TRACERT is a network diagnostic command that displays intermediate network hops between a source and a destination. The supplied Java program starts the operating-system `tracert` command through `ProcessBuilder` and prints its standard output.

## Algorithm

1. Import the `java.util` package.
2. Create a `Scanner` object.
3. Read an IP address or domain name from the user.
4. Create a `ProcessBuilder` with the command `tracert` and the destination host.
5. Start the process.
6. Create a scanner to read the process output.
7. Read the output line by line.
8. Display each line.
9. Close both scanners.

## Source code – `Tracert.java`

```java
import java.util.*;

class Tracert {
    public static void main(String args[]) throws Exception {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter IP address / domain name: ");
        String host = sc.nextLine();

        Process p = new ProcessBuilder("tracert", host).start();

        Scanner s = new Scanner(p.getInputStream());

        while(s.hasNextLine())
            System.out.println(s.nextLine());

        s.close();
        sc.close();
    }
}
```

## Sample output

```text
Enter IP address / domain name : google.com

Tracing route to google.com [142.250.183.14]
over a maximum of 30 hops:
 1 2 ms 1 ms 2 ms 192.168.1.1
 2 10 ms 8 ms 9 ms 10.10.0.1
 3 15 ms 14 ms 16 ms 172.16.0.1
 4 25 ms 23 ms 24 ms 142.250.183.14

Trace complete.
```

## Execution

```bash
javac Tracert.java
java Tracert
```

Enter a domain name or IP address when prompted.

## Result

Thus, the TRACERT program was executed successfully to trace the route from the source to the destination.

---

# Experiment 6 – UDP Server and Client

## Aim

To implement UDP communication between a server and a client using Java `DatagramSocket` and `DatagramPacket`.

## Concept

UDP (User Datagram Protocol) is a connectionless transport-layer protocol. A UDP server can receive datagrams and send a response without establishing a connection. In this experiment, the client sends `Hello Server`, and the server echoes the same message back.

## Algorithm

### Server algorithm

1. Import the `java.net` package.
2. Create a `DatagramSocket` on port `5000`.
3. Create a byte array of size 100.
4. Create a `DatagramPacket` to receive the message.
5. Receive the datagram using `receive()`.
6. Convert the received bytes into a string and display the client's message.
7. Create a response packet using the received data, sender address, and sender port.
8. Send the response using `send()`.
9. Close the DatagramSocket.

### Client algorithm

1. Import the `java.net` package.
2. Create a `DatagramSocket`.
3. Convert the message `Hello Server` into bytes.
4. Create a packet addressed to `localhost` on port `5000`.
5. Send the packet to the server.
6. Create a byte array and a packet to receive the reply.
7. Receive the response.
8. Convert and display the response.
9. Close the DatagramSocket.

## Source code

### `Server.java`

```java
import java.net.*;

class Server {
    public static void main(String args[]) throws Exception {
        DatagramSocket ds = new DatagramSocket(5000);

        byte b[] = new byte[100];
        DatagramPacket dp = new DatagramPacket(b, b.length);

        ds.receive(dp);

        System.out.println("Client: " +
            new String(dp.getData(), 0, dp.getLength()));

        ds.send(new DatagramPacket(dp.getData(),
            dp.getLength(), dp.getAddress(), dp.getPort()));

        ds.close();
    }
}
```

### `Client.java`

```java
import java.net.*;

class Client {
    public static void main(String args[]) throws Exception {
        DatagramSocket ds = new DatagramSocket();

        byte b[] = "Hello Server".getBytes();

        ds.send(new DatagramPacket(b, b.length,
            InetAddress.getByName("localhost"), 5000));

        byte r[] = new byte[100];
        DatagramPacket dp = new DatagramPacket(r, r.length);

        ds.receive(dp);

        System.out.println("Server: " +
            new String(dp.getData(), 0, dp.getLength()));

        ds.close();
    }
}
```

## Sample output

**Server terminal**

```text
Client: Hello Server
```

**Client terminal**

```text
Server: Hello Server
```

## Execution

Save both files in the same folder. Open two terminals.

**Terminal 1 – server**

```bash
javac Server.java
java Server
```

**Terminal 2 – client**

```bash
javac Client.java
java Client
```

Start the server before running the client. Both programs use `localhost` and port `5000`.

## Result

Thus, the UDP server and client programs were executed successfully to establish message communication using DatagramSocket.

---

# Experiment 7 – TCP Echo Server and Client

## Aim

To implement TCP communication between a server and a client using Java `Socket` and `ServerSocket` programming.

## Concept

TCP (Transmission Control Protocol) is a connection-oriented transport-layer protocol. It provides reliable and ordered delivery of a byte stream. In this experiment, the client sends a message to the server, and the server sends the same message back as an echo response.

## Algorithm

### Server algorithm

1. Import the `java.net` and `java.io` packages.
2. Create a `ServerSocket` on port `5000`.
3. Wait for a client connection using `accept()`.
4. Create a `DataInputStream` from the socket input stream.
5. Create a `DataOutputStream` from the socket output stream.
6. Read the client's message using `readUTF()`.
7. Display the received message.
8. Send the same message to the client using `writeUTF()`.
9. Close the server socket.

### Client algorithm

1. Import the `java.net` and `java.io` packages.
2. Create a `Socket` connecting to `localhost` on port `5000`.
3. Create a `DataInputStream` from the socket input stream.
4. Create a `DataOutputStream` from the socket output stream.
5. Send `Hello Server` using `writeUTF()`.
6. Read the server's response using `readUTF()`.
7. Display the response.
8. Close the client socket.

## Source code

### `Server.java`

```java
import java.net.*;
import java.io.*;

class Server {
    public static void main(String args[]) throws Exception {
        ServerSocket ss = new ServerSocket(5000);
        Socket s = ss.accept();

        DataInputStream in =
            new DataInputStream(s.getInputStream());

        DataOutputStream out =
            new DataOutputStream(s.getOutputStream());

        String msg = in.readUTF();
        System.out.println("Client: " + msg);

        out.writeUTF(msg);

        ss.close();
    }
}
```

### `Client.java`

```java
import java.net.*;
import java.io.*;

class Client {
    public static void main(String args[]) throws Exception {
        Socket s = new Socket("localhost", 5000);

        DataInputStream in =
            new DataInputStream(s.getInputStream());

        DataOutputStream out =
            new DataOutputStream(s.getOutputStream());

        out.writeUTF("Hello Server");

        System.out.println("Server: " + in.readUTF());

        s.close();
    }
}
```

## Sample output

**Server terminal**

```text
Client: Hello Server
```

**Client terminal**

```text
Server: Hello Server
```

## Execution

Save both source files in the same folder. Open two terminals.

**Terminal 1 – server**

```bash
javac Server.java
java Server
```

**Terminal 2 – client**

```bash
javac Client.java
java Client
```

Run the server first, then the client. Both programs use port `5000` and `localhost`.

## Result

Thus, the TCP Echo Server and Client programs were executed successfully to establish reliable communication using TCP sockets.

---

## Quick Reference

| No. | Experiment | Main Java classes / methods | Source files |
|---:|---|---|---|
| 1 | ARP Server and Client | `DatagramSocket`, `DatagramPacket` | `Server.java`, `Client.java` |
| 2 | PING | `InetAddress`, `isReachable()` | `Ping.java` |
| 3 | CRC | Arrays, XOR (`^`) | `CRC.java` |
| 4 | Hamming Code | Arrays, XOR (`^`) | `Hamming.java` |
| 5 | TRACERT | `ProcessBuilder`, `Scanner` | `Tracert.java` |
| 6 | UDP Server and Client | `DatagramSocket`, `DatagramPacket` | `Server.java`, `Client.java` |
| 7 | TCP Echo Server and Client | `ServerSocket`, `Socket`, streams | `Server.java`, `Client.java` |

## Important Notes

1. **Server-client execution:** For ARP, UDP, and TCP, run the server before starting the client.
2. **Port number:** The supplied server-client examples use port `5000`. Ensure that the port is not already occupied.
3. **Same class names:** ARP, UDP, and TCP use the class names `Server` and `Client`. Keep each experiment in a separate folder to avoid filename and class-name conflicts.
4. **ARP demonstration:** The ARP server returns a hard-coded sample MAC address. It does not perform a real ARP table lookup or resolve the entered IP address on the network.
5. **PING behavior:** `InetAddress.isReachable(5000)` may behave differently from the system `ping` command. Firewall rules, permissions, and network configuration can affect the result.
6. **TRACERT platform:** The supplied program invokes the Windows `tracert` command. It may need modification to use a different operating system's route-tracing command.
7. **Sample output:** Network addresses, hop counts, response times, and reachability results can differ from the sample output depending on the environment.
8. **CRC and Hamming:** The supplied CRC implementation detects errors using a non-zero remainder. The supplied Hamming implementation is a seven-bit, even-parity, single-bit error-correction example.

## Conclusion

All seven Computer Networks laboratory experiments demonstrate fundamental networking concepts and Java programming techniques, including address mapping demonstrations, host reachability, error detection, error correction, route tracing, and TCP/UDP client-server communication.
