## Macros
Three macros are defined:
 - WRITE_SUCESS - Write sucess code.
 - WRITE_ERROR - Write error code.
 - E24LC256_SIZE - Size of 25LC256 eeprom.

## E24LC256(byte address)
**Type:** _Constructor_  
**Parameters:** address - i2c bus address of 24LC256 chip.  
Initialize the Object.

## bool detect()
**Type:** _boolean_  
**Parameters:** _void_    
Returns true, if 24LC256 chip is detectable on the i2c bus.

## int8_t writeByte(int address, byte data)
**Type:** _8-bit integer_  
**Parameters:** _int_ address - Address of memory cell, _byte_ data - Information to write into the memory    
Writes a byte into eeprom cell address.  
Returns _WRITE_SUCESS_ or _WRITE_ERROR_.

## int8_t writePage(int address,int size, byte *buffer);

## byte readByte(int address);

## int readPage(int address,int size, byte *buffer);
