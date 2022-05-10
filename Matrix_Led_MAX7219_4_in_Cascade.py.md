``import spidev
import time

spi = spidev.SpiDev(0,0)
spi.max_speed_hz = 10000
delay = 0.000001
# Split an integer input into a two byte array to send via SPI
def write_pot(input):
    msb = input >> 8
    lsb = input & 0xFF
    spi.xfer([msb,lsb])
    
def config_display():
    write_pot(0x0C01) # shutdown mode operacion normal
    write_pot(0x0900) # modo no decodificado
    write_pot(0x0A01) # Mmedia intensidad
    write_pot(0x0B17) # Columnas 1-8
    write_pot(0x0F00) # Prueba display
    
def alphb(letra):
    if letra=='A':
        charlist = [0b00011110,#col 8
                    0b00100001,#col 7
                    0b00100001,#col 6
                    0b00100001,#col 5
                    0b00111111,#col 4
                    0b00100001,#col 3
                    0b00100001,#col 2
                    0b00100001]#col 1
    elif letra=='B':
        charlist = [0b00011111,
                    0b00100001,
                    0b00100001,
                    0b00011111,
                    0b00100001,
                    0b00100001,
                    0b00100001,
                    0b00011111]
    elif letra=='C':
        charlist = [0b00111110,
                    0b00000001,
                    0b00000001,
                    0b00000001,
                    0b00000001,
                    0b00000001,
                    0b00000001,
                    0b00111110]
    elif letra=='D':
        charlist = [0b00011111,
                    0b00100001,
                    0b00100001,
                    0b00100001,
                    0b00100001,
                    0b00100001,
                    0b00100001,
                    0b00011111]
    elif letra=='E':
        charlist = [0b00111111,
                    0b00000001,
                    0b00000001,
                    0b00001111,
                    0b00000001,
                    0b00000001,
                    0b00000001,
                    0b00111111]
    elif letra=='F':
        charlist = [0b00111111,
                    0b00000001,
                    0b00000001,
                    0b00001111,
                    0b00000001,
                    0b00000001,
                    0b00000001,
                    0b00000001]
    elif letra=='G':
        charlist = [0b00111110,
                    0b00000001,
                    0b00000001,
                    0b00011111,
                    0b00100001,
                    0b00100001,
                    0b00100001,
                    0b00011110]
    elif letra=='H':
        charlist = [0b00100001,
                    0b00100001,
                    0b00100001,
                    0b00111111,
                    0b00100001,
                    0b00100001,
                    0b00100001,
                    0b00100001]
    elif letra=='I':
        charlist = [0b00011111,
                    0b00000100,
                    0b00000100,
                    0b00000100,
                    0b00000100,
                    0b00000100,
                    0b00000100,
                    0b00011111]
    elif letra=='J':
        charlist = [0b00111111,
                    0b00100000,
                    0b00100000,
                    0b00100000,
                    0b00100000,
                    0b00100001,
                    0b00100001,
                    0b00011110]
    elif letra=='K':
        charlist = [0b00010001,
                    0b00001001,
                    0b00000101,
                    0b00000011,
                    0b00000101,
                    0b00001001,
                    0b00010001,
                    0b00100001]
    elif letra=='L':
        charlist = [0x0800+0b00000001,
                    0x0700+0b00000001,
                    0x0600+0b00000001,
                    0x0500+0b00000001,
                    0x0100+0b00111111]
                    0x0400+0b00000001,
                    0x0300+0b00000001,
                    0x0200+0b00000001,
    elif letra=='M':
        charlist = [0x0800+0b00100001,
                    0x0700+0b00110011,
                    0x0600+0b00101101,
                    0x0500+0b00100001,
                    0x0400+0b00100001,
                    0x0300+0b00100001,
                    0x0200+0b00100001,
                    0x0100+0b00100001]
    
    s


    elif letra=='z':
        charlist = [0b00000000,
                    0b00000000,
                    0b00111111,
                    0b00010000,
                    0b00001000,
                    0b00000100,
                    0b00000010,
                    0b00111111]
    elif letra==' ':
        charlist = [0x0800+0b00000000,
                    0x0700+0b00000000,
                    0x0600+0b00000000,
                    0x0500+0b00000000,
                    0x0400+0b00000000,
                    0x0300+0b00000000,
                    0x0200+0b00000000,
                    0x0100+0b00000000]

    else:
        charlist = [0x0800+0b00000000,
                    0x0700+0b00000000,
                    0x0600+0b00000000,
                    0x0500+0b00000000,
                    0x0400+0b00000000,
                    0x0300+0b00000000,
                    0x0200+0b00000000,
                    0x0100+0b00000000]
    mostrar(charlist)

def mostrar(listCh):
    n = len(listCh)
    write_pot(0x0C00)
    col=0
    for i in range(n):
        col=(8-i)<<8
        write_pot(col+listCh[i])
    write_pot(0x0C01)



def main():
    config_display()
    #while True:
    #print(ca + " ascii number is: " + str(ord(ca)))
    alphb('A')
    time.sleep(5)
    alphb('z')
    

if __name__=="__main__":
    main()
´´