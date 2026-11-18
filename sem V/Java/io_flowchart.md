```mermaid
  

flowchart LR

A(["JAVA INPUT / OUTPUT (I/O)"])

  

A --> B["1. Introduction to I/O"]

A --> C["2. Streams in Java"]

A --> D["3. Standard Console I/O"]

A --> E["4. File Handling"]

A --> F["5. File Handling Concepts"]

A --> G["6. Choosing the Right API"]

A --> H["7. Errors & Best Practices"]

A --> I["8. Quick Revision"]

A --> J["9. Key Takeaways"]

  

%% INTRODUCTION

B --> B1["Input"]

B --> B2["Output"]

B --> B3["I/O Packages"]

B --> B4["I/O Exceptions"]

  

B1 --> B11["Keyboard"]

B1 --> B12["File"]

B1 --> B13["Network"]

B2 --> B21["Console"]

B2 --> B22["File"]

B2 --> B23["Network"]

B3 --> B31["java.io"]

B3 --> B32["java.nio.file"]

B32 --> B321["Path"]

B32 --> B322["Files"]

B4 --> B41["IOException"]

B4 --> B42["FileNotFoundException"]

B4 --> B43["Handle or propagate exception"]

  

%% STREAMS

C --> C1["Byte Streams"]

C --> C2["Character Streams"]

C --> C3["Stream Processing Pattern"]

  

C1 --> C11["InputStream"]

C1 --> C12["OutputStream"]

C11 --> C111["FileInputStream"]

C11 --> C112["BufferedInputStream"]

C11 --> C113["ByteArrayInputStream"]

C11 --> C114["DataInputStream"]

C11 --> C115["ObjectInputStream"]

C12 --> C121["FileOutputStream"]

C12 --> C122["BufferedOutputStream"]

C12 --> C123["ByteArrayOutputStream"]

C12 --> C124["DataOutputStream"]

C12 --> C125["ObjectOutputStream"]

  

C2 --> C21["Reader"]

C2 --> C22["Writer"]

C21 --> C211["FileReader"]

C21 --> C212["BufferedReader"]

C21 --> C213["InputStreamReader"]

C21 --> C214["StringReader"]

C22 --> C221["FileWriter"]

C22 --> C222["BufferedWriter"]

C22 --> C223["OutputStreamWriter"]

C22 --> C224["StringWriter"]

C22 --> C225["PrintWriter"]

  

C1 --> C13["Binary Data"]

C2 --> C23["Text Data"]

C3 --> C31["Open stream"]

C31 --> C32["Read / Write"]

C32 --> C33{"More data?"}

C33 -->|"Yes"| C32

C33 -->|"No"| C34["Close stream"]

C31 -.->|"I/O failure"| C35["Handle IOException"]

C32 -.->|"I/O failure"| C35

C35 --> C34

C34 --> C36["End"]

  

%% CONSOLE I/O

D --> D1["Standard Streams"]

D --> D2["Console Output"]

D --> D3["Console Input"]

  

D1 --> D11["System.in"]

D1 --> D12["System.out"]

D1 --> D13["System.err"]

D11 --> D111["InputStream"]

D12 --> D121["PrintStream"]

D13 --> D131["PrintStream"]

  

D2 --> D21["print()"]

D2 --> D22["println()"]

D2 --> D23["printf()"]

D23 --> D231["%s String"]

D23 --> D232["%d Integer"]

D23 --> D233["%f Float"]

D23 --> D234["%.2f Two decimal places"]

D23 --> D235["%c Character"]

D23 --> D236["%b Boolean"]

D23 --> D237["%n Line separator"]

  

D3 --> D31["Scanner"]

D3 --> D32["BufferedReader"]

D3 --> D33["Console"]

  

D31 --> D311["next()"]

D31 --> D312["nextLine()"]

D31 --> D313["nextInt()"]

D31 --> D314["nextDouble()"]

D311 --> D315["Reads token"]

D312 --> D316["Reads complete line"]

D313 --> D317["Reads integer"]

D314 --> D318["Reads decimal"]

  

D31 --> D319["nextInt() + nextLine() issue"]

D319 --> D3191["Consume leftover line separator"]

  

D32 --> D321["InputStreamReader"]

D32 --> D322["readLine()"]

D32 --> D323["Integer.parseInt()"]

D32 --> D324["UTF-8 charset"]

  

D33 --> D331["System.console()"]

D33 --> D332["readLine()"]

D33 --> D333["readPassword()"]

D33 --> D334["May return null"]

  

%% FILE HANDLING

E --> E1["File-related Classes"]

E --> E2["Reading Text"]

E --> E3["Writing Text"]

E --> E4["Binary File Operations"]

E --> E5["Modern NIO API"]

E --> E6["Directory Operations"]

  

E1 --> E11["File"]

E1 --> E12["FileInputStream"]

E1 --> E13["FileOutputStream"]

E1 --> E14["FileReader"]

E1 --> E15["FileWriter"]

E1 --> E16["BufferedReader / Writer"]

E1 --> E17["PrintWriter"]

E1 --> E18["Path / Files"]

  

E2 --> E21["FileReader"]

E2 --> E22["BufferedReader"]

E21 --> E23["read()"]

E22 --> E24["readLine()"]

E24 --> E25["Returns null at EOF"]

  

E3 --> E31["FileWriter"]

E3 --> E32["BufferedWriter"]

E3 --> E33["write()"]

E3 --> E34["newLine()"]

E3 --> E35["Append Mode"]

  

E4 --> E41["FileInputStream"]

E4 --> E42["FileOutputStream"]

E4 --> E43["Byte Buffer"]

E4 --> E44["Read bytes"]

E4 --> E45["Write bytes"]

E43 --> E46["Efficient copying"]

  

E5 --> E51["Path.of()"]

E5 --> E52["Files.readString()"]

E5 --> E53["Files.writeString()"]

E5 --> E54["Files.readAllLines()"]

E5 --> E55["Files.exists()"]

E5 --> E56["Files.newBufferedReader()"]

E5 --> E57["Files.newBufferedWriter()"]

E5 --> E58["Files.lines()"]

  

E6 --> E61["Files.createDirectories()"]

E6 --> E62["Path.resolve()"]

E6 --> E63["Files.deleteIfExists()"]

  

%% FILE CONCEPTS

F --> F1["Overwrite vs Append"]

F --> F2["Buffering"]

F --> F3["Flushing"]

F --> F4["Closing Resources"]

F --> F5["Character Encoding"]

F --> F6["File Paths"]

  

F1 --> F11["Overwrite: Default"]

F1 --> F12["Append: true / APPEND"]

F2 --> F21["Temporary memory area"]

F2 --> F22["Fewer low-level I/O operations"]

F2 --> F23["Improved efficiency"]

F3 --> F31["flush()"]

F3 --> F32["Push buffered output"]

F3 --> F33["Not necessarily physical disk commit"]

F4 --> F41["close()"]

F4 --> F42["try-with-resources"]

F4 --> F43["AutoCloseable"]

F4 --> F44["Automatic cleanup"]

F5 --> F51["Charset"]

F5 --> F52["UTF-8"]

F5 --> F53["Encoding: Characters to Bytes"]

F5 --> F54["Decoding: Bytes to Characters"]

F5 --> F55["Use matching charset"]

F6 --> F61["Relative Path"]

F6 --> F62["Absolute Path"]

F6 --> F63["user.dir"]

F6 --> F64["Path.resolve()"]

  

%% API SELECTION

G --> G1["Keyboard Input"]

G --> G2["Console Output"]

G --> G3["Text Files"]

G --> G4["Binary Files"]

G --> G5["File System"]

G --> G6["Primitive Binary Data"]

  

G1 --> G11["Scanner"]

G1 --> G12["BufferedReader"]

G1 --> G13["Console"]

G2 --> G21["System.out.printf()"]

G3 --> G31["Files.readString()"]

G3 --> G32["Files.writeString()"]

G3 --> G33["BufferedReader"]

G4 --> G41["InputStream"]

G4 --> G42["OutputStream"]

G5 --> G51["Path"]

G5 --> G52["Files"]

G6 --> G61["DataInputStream"]

G6 --> G62["DataOutputStream"]

  

%% ERRORS

H --> H1["Common Errors"]

H --> H2["Best Practices"]

  

H1 --> H11["FileNotFoundException"]

H1 --> H12["IOException"]

H1 --> H13["NumberFormatException"]

H1 --> H14["NullPointerException after EOF"]

H1 --> H15["Unexpected Empty Input"]

H1 --> H16["Incorrect Charset"]

H1 --> H17["Lost Buffered Output"]

H1 --> H18["Accidental Overwrite"]

  

H2 --> H21["Use try-with-resources"]

H2 --> H22["Prefer Path and Files"]

H2 --> H23["Specify UTF-8"]

H2 --> H24["Byte streams for binary"]

H2 --> H25["Character streams for text"]

H2 --> H26["Use buffering"]

H2 --> H27["Check EOF"]

H2 --> H28["Handle exceptions"]

H2 --> H29["Avoid closing standard streams"]

H2 --> H210["Process large files incrementally"]

H2 --> H211["Validate user paths"]

  

%% REVISION

I --> I1["Input / Output"]

I --> I2["Streams"]

I --> I3["Console"]

I --> I4["Files"]

I --> I5["Buffer"]

I --> I6["Charset"]

I --> I7["Try-with-resources"]

  

I1 --> I11["Input = Receive data"]

I1 --> I12["Output = Send data"]

I2 --> I21["InputStream / OutputStream"]

I2 --> I22["Reader / Writer"]

I3 --> I31["System.in"]

I3 --> I32["System.out"]

I3 --> I33["System.err"]

I4 --> I41["FileInputStream"]

I4 --> I42["FileOutputStream"]

I4 --> I43["FileReader"]

I4 --> I44["FileWriter"]

I4 --> I45["Path / Files"]

  

%% TAKEAWAYS

J --> J1["Use correct stream type"]

J --> J2["Use suitable console input API"]

J --> J3["Use modern file APIs"]

J --> J4["Use buffering"]

J --> J5["Use try-with-resources"]

J --> J6["Specify correct charset"]

J --> J7["Handle exceptions and EOF"]

  

%% STYLES

classDef root fill:#17365D,color:#fff,stroke:#10243A,stroke-width:3px

classDef section fill:#DCEBFA,color:#17365D,stroke:#3975A8,stroke-width:2px

classDef detail fill:#F3F6FA,color:#25364A,stroke:#8297AD

classDef warning fill:#FCE4D6,color:#9C3700,stroke:#D97941

classDef modern fill:#E2F0D9,color:#245B20,stroke:#70AD47

  

class A root

class B,C,D,E,F,G,H,I,J section

class H1,H11,H12,H13,H14,H15,H16,H17,H18 warning

class E5,E51,E52,E53,E54,E55,E56,E57,E58 modern
```
