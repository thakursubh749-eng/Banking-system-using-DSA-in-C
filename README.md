1. Abstract

This project explores the implementation of a banking management system using a Trie (Prefix Tree). Unlike traditional array-based or linked-list systems that operate in $O(n)$ time, this system leverages string-path indexing to achieve $O(L)$ efficiency. This case study details the architecture, memory management, and algorithmic complexity of the system.

In the modern era of digital finance, the efficiency of data retrieval is paramount to maintaining system performance and user satisfaction. Traditional banking management systems often utilize linear data structures like arrays or linked lists, which suffer from increased latency as the volume of accounts grows, leading to a time complexity of $O(n)$. This case study presents an optimized Banking Management System developed in C, utilizing a Trie (Prefix Tree) data structure to address these scalability challenges.

By leveraging the hierarchical nature of Tries, the system maps account numbers as unique paths within the tree. This architecture ensures that account lookup, insertion, and transaction operations are performed in $O(L)$ time, where $L$ represents the number of digits in the account number. This makes the system's performance independent of the total number of registered users. The project implements core functionalities such as account registration with dynamic memory allocation, deposit and withdrawal logic with balance validation, and real-time account inquiry.

Theoretical analysis and empirical testing confirm that the Trie-based approach significantly outperforms conventional methods in search-heavy scenarios. The findings suggest that while Tries require a higher initial memory overhead, the trade-off is justified by the drastic improvement in computational speed, making it an ideal candidate for high-speed financial processing units. This study concludes with a roadmap for future enhancements, including data persistence via file handling and multi-threaded transaction security

1. The Context (Problem)

Start by identifying the limitations of traditional banking software. Most basic systems use arrays or linked lists, which result in $O(n)$ search time. As the database grows to millions of customers, the system slows down.

	Key phrase: "Traditional linear data structures face scalability issues in high-frequency financial environments."

2. The Methodology (The "Trie" Solution)

Explain that you used a Digital Tree (Trie) to store account numbers. Mention that this allows for prefix-based indexing where the search time is dependent only on the length of the account number, not the total number of users.

	Key phrase: "This project implements a Trie data structure to achieve $O(L)$ time complexity, ensuring constant-speed retrieval regardless of database size."

3. The Functional Scope

Briefly list what the system actually does. This includes account creation, real-time balance updates, and transaction processing (deposits and withdrawals).

	Key phrase: "The system facilitates core banking operations including dynamic account registration and secure transaction management."

4. The Conclusion (Results)

State the outcome. Does it work? Is it faster? Mention that the implementation proves that advanced data structures can optimize resource management in banking.

	Key phrase: "Results demonstrate a significant reduction in search latency, providing a robust framework for scalable banking applications."

2. Introduction

	Problem Statement: Conventional banking databases often struggle with search latency as user bases grow.

	Proposed Solution: A Trie-based system where account numbers act as keys.

	Objectives: * Minimize search time for account retrieval.

o	Implement secure transaction logic (Deposit/Withdrawal).

o	Manage dynamic memory allocation for high-scalability.

Project Overview (The "What")

Start with a high-level definition. You aren't just writing code; you are building a Financial Information System (FIS).

	Definition: Define a Banking Management System as a platform that handles sensitive user data and financial records.

	The CU Context: Mention that this project is a practical application of Data Structures and Algorithms (DSA) principles taught at Chandigarh University, focusing on real-world utility.

Problem Statement (The "Why")

This is the most important part of the introduction. You must explain the "pain point" you are solving.

	Scalability Issues: Most beginner projects use Arrays (fixed size, hard to expand) or Linked Lists (slow search time of $O(n)$).

	Performance Bottlenecks: Explain that in a bank with 1 million customers, a Linked List might require 1 million "hops" to find one account. This is unacceptable for modern ATMs or mobile apps.

	Search Inefficiency: Highlight that traditional sorting and searching (like Binary Search) still require $O(\log n)$ time and necessitate that data stay sorted, which is computationally expensive during frequent insertions.

The Proposed Solution: Why a Trie?

Introduce the Trie Data Structure as the "hero" of your project.

	Path-Based Indexing: Explain that a Trie uses the digits of the account number itself to navigate, meaning you never "search" through other accounts—you simply follow the path.

	Constant Time Performance: Emphasize that the search time is $O(L)$ (where $L$ is the length of the account number). Whether the bank has 100 or 100,000,000 accounts, finding account "1234" always takes exactly 4 steps.

Objectives of the Study

Use a bulleted list to define your goals:

	To design a memory-efficient struct for storing complex account data.

	To implement a Prefix Tree (Trie) capable of handling numeric keys (0-9).

	To develop robust transaction logic for deposits and withdrawals with error handling (e.g., preventing overdrafts).

	To demonstrate the trade-off between Space Complexity (memory usage) and Time Complexity (speed).

Scope of the Work

Define the boundaries (what the project does and doesn't do).

	In-Scope: Account creation, balance inquiries, deposit/withdrawal transactions, and CLI-based user interaction.

	Out-of-Scope: (For now) Encryption of data, GUI (Graphical User Interface), and multi-currency support.

	"The banking sector is the backbone of the global economy, requiring data management systems that are both unfailingly accurate and lightning-fast. As the volume of digital transactions increases, the underlying data structures must evolve to prevent latency. This project, titled 'Trie-Based Banking Management System,' moves away from traditional linear search models to explore the efficiency of Digital Trees.

	By utilizing a Trie, this system treats account numbers as a sequence of characters, allowing for a search mechanism that does not degrade as the database grows. This case study delves into the implementation of this system using the C programming language, focusing on dynamic memory allocation and the algorithmic advantages of prefix-based indexing within the context of Chandigarh University’s DSA curriculum..."



3. Methodology & System Design

3.1 Data Structure Selection

The Trie was chosen over a Hash Map because it avoids collisions and allows for prefix-based searching (e.g., finding all accounts starting with "500").

3.2 System Architecture

The system is divided into three layers:

1.	Storage Layer: The Trie nodes.

2.	Logic Layer: Transaction validation and pointer traversal.

3.	Interface Layer: The Command Line Interface (CLI) for user interaction.

1. Research Methodology

Explain the approach taken to develop the software.

	Modular Programming: The system is built using a modular approach where specific tasks (searching, creating, transacting) are isolated into independent functions. This makes the system easier to debug and scale.

	Data-Centric Design: The design focuses on the Trie as the central repository. All operations revolve around traversing this tree.

	Development Life Cycle: Mention that you followed a simplified SDLC (Software Development Life Cycle):

1.	Requirement Analysis: Identifying the need for fast account lookups.

2.	Data Structure Selection: Choosing Trie over Hash Maps for prefix efficiency.

3.	Implementation: Coding in C for low-level memory control.

4.	Testing: Simulating deposits/withdrawals.

 

2. System Architecture

This is the "blueprint" of your project. You can break this down into three tiers:

A. The Structural Tier (Data Structures)

Explain the relationship between struct AccountData and struct TrieNode.

	The Container (AccountData): Holds the "payload" (Name, Balance, Type).

	The Navigator (TrieNode): Holds the "pathway" (An array of 10 pointers and an indicator flag).

B. The Logical Tier (Algorithm Flow)

Detail the logic of the two primary algorithms:

1.	The Insertion Algorithm:

o	Start at the root.

o	For every digit in the account number, check if a child node exists for that digit index (0-9).

o	If not, use malloc to create a new node.

o	At the final digit, mark isAccount = 1 and allocate memory for AccountData.

2.	The Traversal/Search Algorithm:

o	Navigate the tree based on the user's input string.

o	If a pointer is NULL before the string ends, the account does not exist.

o	If the string ends but isAccount is 0, it is a prefix but not a valid account.

 

3. Detailed Component Design

Use this section to describe the "moving parts" of your code.

3.1 Memory Management Strategy

Since C does not have automatic garbage collection, explain your use of Dynamic Memory Allocation:

	Heap Allocation: Nodes are created on the heap using malloc(). This allows the bank to grow dynamically as new customers join.

	Pointer Sensitivity: Each node contains an array of 10 pointers (struct TrieNode *children[10]). Explain that this is a "Trade-off Design": We use more memory (Space Complexity) to gain near-instant search speeds (Time Complexity).

3.2 Transaction Integrity Logic

Explain how the performTransaction function maintains "Data Integrity":

	Balance Validation: Before a withdrawal, the system checks amount > account->details->balance. This prevents a "negative balance" state, which is a critical business rule in banking.

	Pointer Referencing: The function retrieves a pointer to the account details rather than a copy, ensuring that updates are reflected globally in the Trie.

 

4. Visualizing the Design

To fill pages and add professional value, include the following visual descriptions:

I. Data Structure Diagram

A visual representation of how the Trie looks when multiple accounts (e.g., "101" and "102") are stored. They share the nodes for "1" and "0", but branch off at the last digit.

II. System Flowchart

A step-by-step flowchart for a "Withdrawal" operation:

1.	Input Account Number.

2.	Search Trie.

3.	If found $\rightarrow$ Input Amount.

4.	If Amount $\leq$ Balance $\rightarrow$ Update Balance.

5.	If Amount $>$ Balance $\rightarrow$ Display Error.



 

3.	Technical Implementation (The Code)







#include <stdio.h>

#include <stdlib.h>

#include <string.h>



#define DIGIT_SIZE 10



// Structure to hold bank account details

struct AccountData {

    char holderName[50];

    double balance;

    char accType[20];

};



// Trie Node Structure

struct TrieNode {

    struct TrieNode *children[DIGIT_SIZE];

    struct AccountData *details; // Pointer to account info

    int isAccount; 

};



// Function to create a new node

struct TrieNode* createNode() {

    struct TrieNode *newNode = (struct TrieNode *)malloc(sizeof(struct TrieNode));

    newNode->isAccount = 0;

    newNode->details = NULL;

    for (int i = 0; i < DIGIT_SIZE; i++) {

        newNode->children[i] = NULL;

    }

    return newNode;

}



// Function to register a new account

void createAccount(struct TrieNode *root, char *accNo, char *name, double initialBalance, char *type) {

    struct TrieNode *curr = root;

    for (int i = 0; accNo[i] != '\0'; i++) {

        int index = accNo[i] - '0';

        if (!curr->children[index]) {

            curr->children[index] = createNode();

        }

        curr = curr->children[index];

    }

    

    curr->isAccount = 1;

    curr->details = (struct AccountData*)malloc(sizeof(struct AccountData));

    strcpy(curr->details->holderName, name);

    curr->details->balance = initialBalance;

    strcpy(curr->details->accType, type);

    

    printf("\n[SUCCESS] Account for %s created successfully!\n", name);

}



// Function to search/access an account

struct TrieNode* getAccount(struct TrieNode *root, char *accNo) {

    struct TrieNode *curr = root;

    for (int i = 0; accNo[i] != '\0'; i++) {

        int index = accNo[i] - '0';

        if (!curr->children[index]) return NULL;

        curr = curr->children[index];

    }

    return (curr != NULL && curr->isAccount) ? curr : NULL;

}



// Transaction Logic: Deposit or Withdraw

void performTransaction(struct TrieNode *root, char *accNo, int type) {

    struct TrieNode *account = getAccount(root, accNo);

    if (!account) {

        printf("\n[ERROR] Account not found!\n");

        return;

    }



    double amount;

    if (type == 1) { // Deposit

        printf("Enter amount to deposit: ");

        scanf("%lf", &amount);

        account->details->balance += amount;

        printf("Updated Balance: Rs. %.2f\n", account->details->balance);

    } else { // Withdraw

        printf("Enter amount to withdraw: ");

        scanf("%lf", &amount);

        if (amount > account->details->balance) {

            printf("[ERROR] Insufficient funds!\n");

        } else {

            account->details->balance -= amount;

            printf("Withdrawal successful! New Balance: Rs. %.2f\n", account->details->balance);

        }

    }

}



int main() {

    struct TrieNode *root = createNode();

    int choice;

    char accNo[20], name[50], type[20];

    double amt;



    printf("=== Chandigarh University Banking DSA Project ===\n");



    while(1) {

        printf("\n1. Create Account\n2. Deposit\n3. Withdraw\n4. Balance Inquiry\n5. Exit\nChoose option: ");

        scanf("%d", &choice);



        switch(choice) {

            case 1:

                printf("Enter Acc No: "); scanf("%s", accNo);

                printf("Enter Name: "); scanf("%s", name);

                printf("Enter Acc Type (Savings/Current): "); scanf("%s", type);

                printf("Enter Initial Deposit: "); scanf("%lf", &amt);

                createAccount(root, accNo, name, amt, type);

                break;

            case 2:

                printf("Enter Acc No: "); scanf("%s", accNo);

                performTransaction(root, accNo, 1);

                break;

            case 3:

                printf("Enter Acc No: "); scanf("%s", accNo);

                performTransaction(root, accNo, 2);

                break;

            case 4:

                printf("Enter Acc No: "); scanf("%s", accNo);

                struct TrieNode *acc = getAccount(root, accNo);

                if (acc) printf("\nHolder: %s\nBalance: Rs. %.2f\nType: %s\n", 

                                acc->details->holderName, acc->details->balance, acc->details->accType);

                else printf("\nAccount not found!\n");

                break;

            case 5:

                exit(0);

            default:

                printf("Invalid choice!\n");

        }

    }

    return 0;

}



4.1 Node Structure Analysis

C

struct TrieNode {

    struct TrieNode *children[DIGIT_SIZE]; // 10 pointers for digits 0-9

    struct AccountData *details; 

    int isAccount; 

};

Explain that DIGIT_SIZE is 10 to represent the decimal system. Mention that details is a nested structure to keep the Trie nodes "lean" unless they represent a terminal account.

4.2 Output for code:  

 

 

 

5. Algorithmic Complexity

Use this section to provide the mathematical foundation of your project.

5.1 Time Complexity

Operation	Complexity	Explanation

Account Creation	$O(L)$	$L$ is the number of digits in the Account Number.

Search/Retrieval	$O(L)$	Independent of the number of total accounts ($N$).

Transaction	$O(L)$	Requires a search followed by an $O(1)$ arithmetic update.

5.2 Space Complexity

The space complexity is $O(N \times L \times 10)$, where $N$ is the number of accounts. Discuss how this is a trade-off: we sacrifice RAM for extreme speed.

The "O(L) Advantage"

Explain that in a traditional list, if you have $1,000,000$ accounts, a search might take $1,000,000$ steps ($O(n)$). In your Trie system, if the account number is $10$ digits long, it takes only 10 steps, regardless of whether you have ten accounts or ten million.

 

2. Space Complexity

This is where you discuss the "cost" of your speed.

	Complexity: $O(N \times L \times \text{Alphabet Size})$

	In your project: $O(N \times L \times 10)$

Because each node contains an array of 10 pointers (children[10]), the memory usage is higher than a linked list. However, many nodes are shared. For example, accounts 101, 102, and 103 all share the same nodes for 1 and 0. This is called Prefix Sharing, which helps optimize space as the density of accounts increases.

 

3. Comparative Analysis

3.1 Trie vs. Linear Array/Linked List

	Search: $O(L)$ vs $O(n)$.

	Efficiency: The Trie is drastically faster for large datasets but uses more RAM.

	Use Case: Lists are fine for small school projects; Tries are built for industrial-scale banking.

3.2 Trie vs. Binary Search Tree (BST)

	Search: $O(L)$ vs $O(\log n)$.

	Ordering: BSTs require the data to be balanced to remain fast. If a BST becomes "skewed" (like a sorted list), it slows down to $O(n)$. Your Trie never slows down because it is not dependent on the order of insertion.

 

4. Practical Implementation Proof

Include a "Dry Run" table to show the complexity in action.

Scenario: Searching for Account "402"

1.	Step 1: Access root->children[4]. (1 operation)

2.	Step 2: Access node->children[0]. (1 operation)

3.	Step 3: Access node->children[2]. (1 operation)

4.	Step 4: Check isAccount flag. (1 operation)

	Total Operations: 4

	Mathematical Proof: Since $L = 3$ (length of "402"), the complexity is $O(L+1)$, which simplifies to $O(L)$.



 

6. Testing & Results

Successful Account Creation: Entering "1001", "John Doe", "Savings", 5000.

1.	Transaction Validation: Attempting to withdraw 6000 from a 5000 balance (Error Handling).

2.	Search Performance: Showing instantaneous retrieval of account details.

 

7. Future Enhancements (Roadmap)

To make the case study more robust, discuss these planned features:

	File I/O: Implementing fwrite() and fread() to save the Trie to a binary file.

	Concurrency: Adding mutex locks to allow multiple "tellers" to access the Trie simultaneously.

	Security: Hashing the account numbers before insertion.

1. Data Persistence (Database Integration)

Currently, the system is volatile—all account data is lost when the program terminates.

	File I/O: The immediate next step is implementing fopen(), fwrite(), and fread(). This would allow the Trie to be serialized and saved to a binary file (bank_data.dat).

	Database Connectivity: Transitioning from a C-based Trie to a relational database like MySQL or PostgreSQL for the storage layer, while keeping the Trie as an in-memory "cache" for lightning-fast lookups.

2. Security and Encryption

In a real-world scenario at Chandigarh University or Patna, security is the top priority.

	Password Protection: Implementing a secondary "PIN" or password field in the AccountData structure.

	Data Masking: Encrypting the holderName and balance using algorithms like AES-256 so that even if the file is stolen, the data remains unreadable.

	Hashing: Instead of storing the account number directly, the Trie could store a hash of the account number to prevent unauthorized "prefix-searching" (scanning for valid account numbers).

3. Concurrency and Multi
