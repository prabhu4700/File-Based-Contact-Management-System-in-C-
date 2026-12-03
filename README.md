# File-Based-Contact-Management-System-in-C-
This C++ program manages contacts using a text file so data stays saved after closing. You can add new contacts with name, phone, and email, view all saved contacts, search by name, and delete entries cleanly. It is simple to compile, easy to read, and ready to paste into a GitHub repository for your task submission.




#include <algorithm>
#include <cctype>
#include <fstream>
#include <iostream>
#include <sstream>
#include <string>
#include <vector>

struct Contact {
    std::string name;
    std::string phone;
    std::string email;
};

const std::string FILE_NAME = "contacts.txt";

std::string toLower(const std::string& text) {
    std::string result = text;
    for (char& ch : result) {
        ch = static_cast<char>(std::tolower(static_cast<unsigned char>(ch)));
    }
    return result;
}

std::string sanitizeField(const std::string& field) {
    std::string clean = field;
    std::replace(clean.begin(), clean.end(), '|', '/');
    return clean;
}

std::vector<Contact> loadContacts() {
    std::vector<Contact> contacts;
    std::ifstream in(FILE_NAME);
    if (!in.is_open()) {
        return contacts;
    }

    std::string line;
    while (std::getline(in, line)) {
        if (line.empty()) {
            continue;
        }
        std::stringstream ss(line);
        Contact c;
        if (std::getline(ss, c.name, '|') &&
            std::getline(ss, c.phone, '|') &&
            std::getline(ss, c.email, '|')) {
            contacts.push_back(c);
        }
    }
    return contacts;
}

void saveContacts(const std::vector<Contact>& contacts) {
    std::ofstream out(FILE_NAME, std::ios::trunc);
    for (const auto& c : contacts) {
        out << sanitizeField(c.name) << "|"
            << sanitizeField(c.phone) << "|"
            << sanitizeField(c.email) << "\n";
    }
}

void addContact(std::vector<Contact>& contacts) {
    Contact c;
    std::cout << "Enter full name: ";
    std::getline(std::cin, c.name);
    std::cout << "Enter phone number: ";
    std::getline(std::cin, c.phone);
    std::cout << "Enter email address: ";
    std::getline(std::cin, c.email);

    if (c.name.empty() || c.phone.empty()) {
        std::cout << "Name and phone number are required.\n";
        return;
    }

    contacts.push_back(c);
    saveContacts(contacts);
    std::cout << "Contact added and saved to " << FILE_NAME << ".\n";
}

void viewContacts(const std::vector<Contact>& contacts) {
    if (contacts.empty()) {
        std::cout << "\nNo contacts found.\n";
        return;
    }

    std::cout << "\n--- Saved Contacts ---\n";
    for (size_t i = 0; i < contacts.size(); ++i) {
        std::cout << (i + 1) << ". " << contacts[i].name
                  << " | Phone: " << contacts[i].phone
                  << " | Email: " << contacts[i].email << "\n";
    }
}

void searchContact(const std::vector<Contact>& contacts) {
    if (contacts.empty()) {
        std::cout << "\nNo contacts to search.\n";
        return;
    }

    std::string query;
    std::cout << "Enter name to search: ";
    std::getline(std::cin, query);
    std::string needle = toLower(query);

    bool found = false;
    std::cout << "\n--- Search Results ---\n";
    for (const auto& c : contacts) {
        if (toLower(c.name).find(needle) != std::string::npos) {
            std::cout << "Name: " << c.name
                      << " | Phone: " << c.phone
                      << " | Email: " << c.email << "\n";
            found = true;
        }
    }

    if (!found) {
        std::cout << "No matching contact found.\n";
    }
}

void deleteContact(std::vector<Contact>& contacts) {
    if (contacts.empty()) {
        std::cout << "\nNo contacts to delete.\n";
        return;
    }

    viewContacts(contacts);
    int index;
    std::cout << "Enter contact number to delete (0 to cancel): ";
    if (!(std::cin >> index)) {
        std::cin.clear();
        std::cin.ignore(10000, '\n');
        std::cout << "Invalid input.\n";
        return;
    }
    std::cin.ignore(10000, '\n');

    if (index == 0) {
        std::cout << "Deletion cancelled.\n";
        return;
    }

    if (index < 1 || static_cast<size_t>(index) > contacts.size()) {
        std::cout << "Invalid contact number.\n";
        return;
    }

    std::string removedName = contacts[static_cast<size_t>(index) - 1].name;
    contacts.erase(contacts.begin() + static_cast<long>(index - 1));
    saveContacts(contacts);
    std::cout << "Deleted contact: " << removedName << "\n";
}

int main() {
    std::vector<Contact> contacts = loadContacts();
    int choice = 0;

    while (true) {
        std::cout << "\n=== Contact Management System ===\n"
                  << "1. Add Contact\n"
                  << "2. View All Contacts\n"
                  << "3. Search Contact by Name\n"
                  << "4. Delete Contact\n"
                  << "5. Exit\n"
                  << "Choose an option: ";

        if (!(std::cin >> choice)) {
            std::cin.clear();
            std::cin.ignore(10000, '\n');
            std::cout << "Please enter a number from 1 to 5.\n";
            continue;
        }
        std::cin.ignore(10000, '\n');

        switch (choice) {
            case 1:
                addContact(contacts);
                break;
            case 2:
                viewContacts(contacts);
                break;
            case 3:
                searchContact(contacts);
                break;
            case 4:
                deleteContact(contacts);
                break;
            case 5:
                std::cout << "Exiting program. Contacts saved in " << FILE_NAME << ".\n";
                return 0;
            default:
                std::cout << "Invalid choice. Select 1 to 5.\n";
                break;
        }
    }
}
