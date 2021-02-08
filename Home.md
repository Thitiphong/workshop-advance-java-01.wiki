# Workshop 01 :: [Circular Buffer](https://en.wikipedia.org/wiki/Circular_buffer)
Class = CircularBuffer
# Methods ? or Functions ?
1. public CircularBuffer(int size)
1. public char[] Read(size) 
1. public CircularBuffer Write(data char[]) 
1. public CircularBuffer Remove(int size)


* User
  + create() // default size = 10
  + create(int size) : void
  + write(String input): void. // FullBufferException
  + read() : string // EmptyBufferException
  + getSize() : int
  + isEmpty() : boolean
  + isFull() : boolean
* Developer
  + writePointer
  + readPointer
