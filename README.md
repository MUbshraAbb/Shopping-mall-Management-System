#include <iostream>
using namespace std;

class Product {
protected:
    string name;
    double price;
public:
    Product(string n, double p) : name(n), price(p) {}
    virtual void display() const {
        cout << name << " - $" << price;
    }
    virtual double getPrice() const { return price; }
    virtual string getName() const { return name; }
    virtual ~Product() {}
};

class Electronics : public Product {
public:
    Electronics(string n, double p) : Product(n, p) {}
};

class Clothing : public Product {
public:
    Clothing(string n, double p) : Product(n, p) {}
};

class Groceries : public Product {
public:
    Groceries(string n, double p) : Product(n, p) {}
};

class Cart {
    Product* items[100];  
    int count;            
public:
    Cart() : count(0) {}

    void addItem(Product* p) {
        if (count < 100) {
            items[count++] = p;
            cout << "\n>>> " << p->getName() << " added to cart! <<<\n";
        } else {
            cout << "\n[Cart is full! Cannot add more items]\n";
        }
    }

    void displayCart() {
        if (count == 0) {
            cout << "\n[Cart is empty]\n";
            return;
        }
        cout << "\n========= YOUR CART =========\n";
        double total = 0;
        for (int i = 0; i < count; i++) {
            cout << i+1 << ". ";
            items[i]->display();
            cout << "\n";
            total += items[i]->getPrice();
        }
        cout.setf(ios::fixed);
        cout.precision(2);
        cout << "-----------------------------\n";
        cout << "Total (before tax/discount): $" << total << "\n";
    }

    void checkout() {
        if (count == 0) {
            cout << "\n[Cart is empty. Nothing to checkout.]\n";
            return;
        }
        double total = 0;
        for (int i = 0; i < count; i++) {
            total += items[i]->getPrice();
        }

        double tax = total * 0.08; 
        double discount = (total > 200) ? total * 0.1 : 0; 
        double finalAmount = total + tax - discount;

        cout.setf(ios::fixed);
        cout.precision(2);
        cout << "\n========= FINAL BILL =========\n";
        for (int i = 0; i < count; i++) {
            cout << "- " << items[i]->getName() << " : $" << items[i]->getPrice() << "\n";
        }
        cout << "-----------------------------\n";
        cout << "Subtotal     : $" << total << "\n";
        cout << "Tax (8%)     : $" << tax << "\n";
        cout << "Discount     : -$" << discount << "\n";
        cout << "-----------------------------\n";
        cout << "Final Amount : $" << finalAmount << "\n";
        cout << "==============================\n";
        cout << "Thank you for shopping with us!\n";

        
        for (int i = 0; i < count; i++) {
            delete items[i];
        }
        count = 0; 
    }
};

bool login() {
    string user, pass;
    cout << "\n===== LOGIN PAGE =====\n";
    cout << "Username: ";
    cin >> user;
    cout << "Password: ";
    cin >> pass;
    if (user == "admin" && pass == "1234") {
        cout << "\n>>> Login successful! Welcome, " << user << " <<<\n";
        return true;
    }
    cout << "\n[Invalid credentials]\n";
    return false;
}

int main() {
    cout << "==========================================\n";
    cout << "   WELCOME TO SHOPPING MALL MANAGEMENT   \n";
    cout << "==========================================\n";

    if (!login()) return 0;

    Cart cart;
    int choice;
    do {
        cout << "\n============= MAIN MENU =============\n";
        cout << "1. Electronics\n";
        cout << "2. Clothing\n";
        cout << "3. Groceries\n";
        cout << "4. View Cart\n";
        cout << "5. Checkout\n";
        cout << "6. Logout\n";
        cout << "====================================\n";
        cout << "Enter choice: ";
        cin >> choice;

        switch(choice) {
            case 1: {
                cout << "\n--- Electronics ---\n";
                cout << "1. Laptop - $800\n2. Headphones - $50\n3. Smartphone - $600\n";
                int c; cin >> c;
                if (c==1) cart.addItem(new Electronics("Laptop", 800));
                else if (c==2) cart.addItem(new Electronics("Headphones", 50));
                else if (c==3) cart.addItem(new Electronics("Smartphone", 600));
                else cout << "Invalid option!\n";
                break;
            }
            case 2: {
                cout << "\n--- Clothing ---\n";
                cout << "1. T-shirt - $20\n2. Jeans - $40\n3. Jacket - $100\n";
                int c; cin >> c;
                if (c==1) cart.addItem(new Clothing("T-shirt", 20));
                else if (c==2) cart.addItem(new Clothing("Jeans", 40));
                else if (c==3) cart.addItem(new Clothing("Jacket", 100));
                else cout << "Invalid option!\n";
                break;
            }
            case 3: {
                cout << "\n--- Groceries ---\n";
                cout << "1. Milk - $3\n2. Bread - $2\n3. Rice - $10\n";
                int c; cin >> c;
                if (c==1) cart.addItem(new Groceries("Milk", 3));
                else if (c==2) cart.addItem(new Groceries("Bread", 2));
                else if (c==3) cart.addItem(new Groceries("Rice", 10));
                else cout << "Invalid option!\n";
                break;
            }
            case 4:
                cart.displayCart();
                break;
            case 5:
                cart.checkout();
                break;
            case 6:
                cout << "\n>>> Logging out... Goodbye! <<<\n";
                break;
            default:
                cout << "Invalid choice. Try again.\n";
        }
    } while (choice != 6);

    return 0;
}
