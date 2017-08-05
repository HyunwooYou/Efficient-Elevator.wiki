## The mathematical formulas used in the application

### 1. Null

- Null
      
      private int getInclination(int prevX, int prevY, int currX, int currY) {
         int inclination;

         if((currX - prevX) != 0){ // ArithmeticException : divide by zero.
             inclination = (int)(((float)(currY - prevY)/(float)(currX - prevX))*10);
         }else{
             inclination = 0;
         }

         return inclination;
      }

***
### 2. Null
- Null

       public int getStandardDeviation(final List<Integer> list, final int average){
          float standardDeviation = 0;

          for(int i=0; i<list.size(); i++){
              standardDeviation += (list.get(i) - average) * (list.get(i) - average);
          }
          if(list.size() != 0){
              standardDeviation = standardDeviation / (list.size() - 1);
          }

          standardDeviation = (float) Math.sqrt((double)standardDeviation);
          standardDeviation = (float) Math.sqrt((double)standardDeviation);

          return (int)standardDeviation;
      }

