Simply put, it is a metric used to measure how 2 messages, equal in length, differ from each other. It measures the number of differing corresponding symbols there are between a pair of messages. These messages are known as strings, which are presented as a vector within a finite area, and the distance is expressed as the number of different positions between the strings. To give you an example, "Blot" and "Spot" has a Hamming's distance of 2. 

Additionally, there is a term known as minimum Hamming's distance. This is a measure used to define certain beliefs like error correction codes and error detection.

Error detection is defined as the Code C, whereby C is detected if the minimum Hamming's distance between two codewords is (k+1), where k= number of information bits.

To further add on Hamming's distance, there is a term known as parity checks, which is a method used to detect single bit errors without correction/rectification. 1 bit will be reserved by the sender to tune, and the leftover bits are for messages. If there is an odd number of 1s, the special bit (0) will flip to 1 to even out the number of 1s. If there are an even number of 1s, the special bit does not need to flip and remains 0. However, this means that if there are an even number of errors, it cannot be detected, making parity checks reliable to an extent.

Error correcting Code technology is more reliable as it is not much more costly than parity check, yet by using the same data, can detect as well as correct any incorrect codes.

To conclude, there are no definite methods that can provide 100% confidence that the received message is accurate. In this vast space full of codewords as well as messages, only SOME messages will ever be considered truly valid.


