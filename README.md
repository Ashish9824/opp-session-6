# opp-session-6



#include <iostream>
#include <string>
using namespace std;

// Base class
class Room {
private:
    int room_no;
    string guest;
    int nights;

public:
    Room(int r, string g, int n) {
        room_no = r;
        guest = g;
        nights = (n >= 1) ? n : 1;
    }

    // Getters
    int get_room_no() {
        return room_no;
    }

    string get_guest() {
        return guest;
    }

    int get_nights() {
        return nights;
    }

    // Setter with validation
    void set_nights(int n) {
        if (n < 1) {
            cout << "Invalid nights! Old value retained." << endl;
        } else {
            nights = n;
        }
    }

    void show() {
        cout << "Room No: " << get_room_no() << endl;
        cout << "Guest: " << get_guest() << endl;
        cout << "Nights: " << get_nights() << endl;
    }

    // Bill overloading
    double bill(double rate) {
        return get_nights() * rate;
    }

    double bill(double rate, double discount_percent) {
        double total = bill(rate);
        return total - total * discount_percent / 100;
    }

    double bill(double rate, double discount_percent, double gst_percent) {
        double total = bill(rate, discount_percent);
        return total + total * gst_percent / 100;
    }

    // Task 4: Abstract class
    virtual double tariff() = 0;
};

// Standard Room
class StandardRoom : public Room {
protected:
    bool breakfast;

public:
    StandardRoom(int r, string g, int n, bool b)
        : Room(r, g, n) {
        breakfast = b;
    }

    void set_breakfast(bool b) {
        breakfast = b;
    }

    double tariff() override {
        return 1500 + (breakfast ? 200 : 0);
    }
};

// Deluxe Room
class DeluxeRoom : public Room {
protected:
    double ac_charge;

public:
    DeluxeRoom(int r, string g, int n, double ac)
        : Room(r, g, n) {
        ac_charge = ac;
    }

    void set_ac_charge(double ac) {
        ac_charge = ac;
    }

    double tariff() override {
        return 2500 + ac_charge;
    }
};

// Suite Room derives from DeluxeRoom
class SuiteRoom : public DeluxeRoom {
protected:
    bool has_lounge;

public:
    SuiteRoom(int r, string g, int n, double ac, bool lounge)
        : DeluxeRoom(r, g, n, ac) {
        has_lounge = lounge;
    }

    void set_has_lounge(bool lounge) {
        has_lounge = lounge;
    }

    double tariff() override {
        return 4000 + ac_charge + (has_lounge ? 500 : 0);
    }
};

int main() {

    // Six room objects
    StandardRoom s1(101, "Ashu", 2, true);
    StandardRoom s2(102, "Rahul", 2, false);

    DeluxeRoom d1(103, "Amit", 2, 300);
    DeluxeRoom d2(104, "Raj", 2, 500);

    SuiteRoom su1(105, "Jay", 2, 0, true);
    SuiteRoom su2(106, "Dev", 2, 0, false);

    // Task 1: Testing setter validation
    cout << "----- SETTER TEST -----" << endl;

    s1.set_nights(0);
    s1.set_nights(-3);

    cout << "Current Nights: " << s1.get_nights() << endl;

    // Task 2: Using public setters
    s1.set_breakfast(true);
    d1.set_ac_charge(300);
    su1.set_has_lounge(true);

    // Display room information
    cout << "\n----- ROOM DETAILS -----" << endl;
    s1.show();
    d1.show();
    su1.show();

    // Bill calculations
    cout << "\n----- BILL DETAILS -----" << endl;
    cout << "Normal Bill: " << s1.bill(2000) << endl;
    cout << "Discount Bill: " << s1.bill(2000, 10) << endl;
    cout << "GST Bill: " << s1.bill(2000, 10, 12) << endl;

    // Task 3 and 4: Runtime polymorphism
    Room* rooms[6] = {
        &s1, &s2, &d1, &d2, &su1, &su2
    };

    double total = 0;

    cout << "\n----- ROOM TARIFFS -----" << endl;

    for (int i = 0; i < 6; i++) {
        double amount = rooms[i]->tariff();

        cout << "Room " << i + 1
             << ": Rs. " << amount << endl;

        total += amount;
    }

    cout << "Total Daily Income: Rs. " << total << endl;

    return 0;
}
