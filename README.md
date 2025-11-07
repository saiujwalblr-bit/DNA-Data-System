#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Max size for user input string
#define MAX_INPUT_SIZE 256

// --- Core Encoding Functions (Unchanged) ---

char* char_to_binary_string(char c) {
    char* binary_str = (char*)malloc(9 * sizeof(char));
    if (binary_str == NULL) return NULL;
    for (int i = 0; i < 8; i++) {
        binary_str[i] = ((c >> (7 - i)) & 1) ? '1' : '0';
    }
    binary_str[8] = '\0';
    return binary_str;
}

char binary_string_to_char(const char* binary_str) {
    char result = 0;
    for (int i = 0; i < 8; i++) {
        if (binary_str[i] == '1') {
            result = (result << 1) | 1;
        } else if (binary_str[i] == '0') {
            result = (result << 1);
        } else {
            return '\0';
        }
    }
    return result;
}

char* binary_to_dna(const char* binary_string) {
    int len = strlen(binary_string);
    int dna_len = (len + 1) / 2;
    char* dna_sequence = (char*)malloc((dna_len + 1) * sizeof(char));
    if (dna_sequence == NULL) return NULL;

    int dna_index = 0;
    for (int i = 0; i < len; i += 2) {
        char b1 = binary_string[i];
        char b2 = (i + 1 < len) ? binary_string[i+1] : '0';

        if (b1 == '0' && b2 == '0') dna_sequence[dna_index] = 'A';
        else if (b1 == '0' && b2 == '1') dna_sequence[dna_index] = 'T';
        else if (b1 == '1' && b2 == '0') dna_sequence[dna_index] = 'C';
        else if (b1 == '1' && b2 == '1') dna_sequence[dna_index] = 'G';
        else dna_sequence[dna_index] = '?';
        dna_index++;
    }

    dna_sequence[dna_len] = '\0';
    return dna_sequence;
}

char* dna_to_binary(const char* dna_sequence) {
    int dna_len = strlen(dna_sequence);
    char* binary_string = (char*)malloc((dna_len * 2 + 1) * sizeof(char));
    if (binary_string == NULL) return NULL;
    binary_string[0] = '\0';

    for (int i = 0; i < dna_len; i++) {
        char base = dna_sequence[i];
        if (base == 'A')      strcat(binary_string, "00");
        else if (base == 'T') strcat(binary_string, "01");
        else if (base == 'C') strcat(binary_string, "10");
        else if (base == 'G') strcat(binary_string, "11");
        else                  strcat(binary_string, "??");
    }
    return binary_string;
}

void print_dna_helix(const char* dna_sequence) {
    int len = strlen(dna_sequence);
    if (len == 0) return;

    printf("\n--- IMPROVED DNA Double Helix Visualization ---\n");

    for (int i = 0; i < len; i++) {
        char base1 = dna_sequence[i];
        char base2;

        if (base1 == 'A') base2 = 'T';
        else if (base1 == 'T') base2 = 'A';
        else if (base1 == 'C') base2 = 'G';
        else if (base1 == 'G') base2 = 'C';
        else base2 = '?';

        int pos = i % 12;
        int left_offset;
        int link_length;

        if (pos <= 6) {
            left_offset = 6 - pos;
            link_length = pos * 2;
        } else {
            left_offset = pos - 6;
            link_length = (12 - pos) * 2;
        }

        for (int j = 0; j < left_offset; j++) {
            printf(" ");
        }

        printf("%c", base1);

        for (int j = 0; j < link_length; j++) {
            printf("-");
        }

        printf("%c", base2);

        printf("\n");
    }
    printf("---------------------------------------------\n");
}

// --- Main Execution Block (Modified for User Input) ---

int main() {
    char data_to_encode_buffer[MAX_INPUT_SIZE];

    // Prompt for user input
    printf("Enter the text you want to encode into DNA (max %d chars): \n", MAX_INPUT_SIZE - 1);

    // Read the user input string (up to MAX_INPUT_SIZE-1 characters)
    if (fgets(data_to_encode_buffer, MAX_INPUT_SIZE, stdin) == NULL) {
        printf("Error reading input.\n");
        return 1;
    }

    // Remove the newline character if it was read by fgets
    data_to_encode_buffer[strcspn(data_to_encode_buffer, "\n")] = 0;

    const char* data_to_encode = data_to_encode_buffer;
    int data_len = strlen(data_to_encode);

    // 1. Convert text to one massive binary string
    // Calculate total memory needed: 8 bits per character + 1 for null terminator
    char* binary_data = (char*)malloc((data_len * 8 + 1) * sizeof(char));
    if (binary_data == NULL) return 1;
    binary_data[0] = '\0';

    printf("\n--- Step 1: Text to Binary Conversion ---\n");

    for (int i = 0; i < data_len; i++) {
        char current_char = data_to_encode[i];
        char* char_bin = char_to_binary_string(current_char);

        if (char_bin == NULL) { free(binary_data); return 1; }

        // Explicitly print the binary representation for each character
        printf("Character '%c' (ASCII %d): %s\n", current_char, (int)current_char, char_bin);

        strcat(binary_data, char_bin);
        free(char_bin);
    }
    printf("\nOriginal Binary Data: %s\n", binary_data);
    printf("Original Binary Data Length: %zu bits\n", strlen(binary_data));

    // 2. Convert binary string to DNA sequence
    printf("\n--- Step 2: Binary to DNA Encoding ---\n");
    char* dna_encoded_data = binary_to_dna(binary_data);
    if (dna_encoded_data == NULL) { free(binary_data); return 1; }

    printf("DNA Encoded Data: %s\n", dna_encoded_data);
    printf("DNA Encoded Data Length: %zu bases\n", strlen(dna_encoded_data));

    // 3. Visualization
    print_dna_helix(dna_encoded_data);

    // --- Decoding and Verification ---

    // 4. Convert DNA sequence back to binary string
    char* binary_decoded_data = dna_to_binary(dna_encoded_data);

    // 5. Convert binary back to text
    int decoded_bin_len = strlen(binary_decoded_data);
    int decoded_text_len = decoded_bin_len / 8;
    char* decoded_text = (char*)malloc((decoded_text_len + 1) * sizeof(char));

    for (int i = 0; i < decoded_text_len; i++) {
        char temp_bin[9];
        strncpy(temp_bin, binary_decoded_data + (i * 8), 8);
        temp_bin[8] = '\0';
        decoded_text[i] = binary_string_to_char(temp_bin);
    }
    decoded_text[decoded_text_len] = '\0';

    printf("\n--- Step 3: Decoding and Verification ---\n");
    printf("Binary Decoded Data: %s\n", binary_decoded_data);
    printf("Decoded Text: \"%s\"\n", decoded_text);

    // --- Free Memory ---
    free(binary_data);
    free(dna_encoded_data);
    free(binary_decoded_data);
    free(decoded_text);

    return 0;
}
