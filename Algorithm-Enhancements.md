# Fast sin/cos using tables

http://stackoverflow.com/questions/13042110/create-a-fast-sin-function-to-improve-fps-fast-sin-function
float *table = malloc(1000 * sizeof(float));
for(int i = 0; i < 1000; i++){
  table[i] = sin(i/1000.0);
}

void fastSin(float x){
  int index = x * 1000.0;
  return table[index];
}


# Fast sin/cos using Taylor Series and Remez

http://lolengine.net/blog/2011/12/21/better-function-approximations

# Another Sin optimization

http://stackoverflow.com/questions/163365/how-do-i-make-a-c-macro-behave-like-a-function