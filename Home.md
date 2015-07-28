# Welcome to the libblowfish wiki!

This project is in a very early stage, but should be useful for some purposes.

## A very basic HowTo

### Encryption and decryption

Currently, the most convenient way to encrypt or decrypt anything using this library is through cipher feedback mode (CFB) encryption or decryption.

**Encryption:**

The basic process is:

    // You need an encryption key and an initialization vector
    char     *key        = "<your encryption key>";
    uint64_t init_vector = <a_random_value>;
    
    // Initialize the cipher
    bf_cfb64_state *cfb_mode_state = blowfish_cfb64_create(
        (const unsigned char *) key,
        strlen(key),
        init_vector
    );  
    
    if (cfb_mode_state != NULL)
    {
        <loop to fetch your data>
        {
            // Read plain text in chunks that are a multiple of 8 bytes (64 bits) in length
            char *data = read_from_your_input();
    
            // Encrypt the data
            blowfish_cfb64_encrypt(cfb_mode_state, data, strlen(data));
    
            // Write the cipher text to your output
            write_to_your_output(data);
        }
        // The last chunk does not need to be a multiple of 8 bytes (64 bits)
        char *data = read_from_your_input();
    
        // Encrypt the data
        blowfish_cfb64_encrypt(cfb_mode_state, data, strlen(data));
    
        // Write the cipher text to your output
        write_to_your_output(data);
    
        // Free the resources used by the cipher
        blowfish_cfb64_destroy(cfb_mode_state);
    }
    else
    {
        // You are out of memory, handle the problem
    }

**Decryption**

Decryption works the same way, but instead of blowfish_cfb64_encrypt(), you simply call blowfish_cfb64_decrypt().

**Reusing the cipher's state object**

If you want to reuse the same cipher_state that you just created, you can reinitialize it:

    blowfish_init(cfb_mode_state->cipher_state);
    blowfish_set_key(cfb_mode_state->cipher_state, (const unsigned char *) key, strlen(key));
    blowfish_cfb64_set_init_vector(cfb_mode_state, init_vector);

If you want to reset only the initialization vector, but want to keep the same key:

    blowfish_cfb64_set_init_vector(cfb_mode_state, init_vector);

