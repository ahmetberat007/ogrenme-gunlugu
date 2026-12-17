# Sarrus Yöntemi
3x3 matrislerde determinant hesabında kullandığımız yöntemlerden biridir.

## Nerede Karşılaştım ?
bu yöntemi ilk kez lineer cebir dersinde hocamız tarafından gösterildiğinde gördüm. 

## Ne Öğrendim ?
sarrus yöntemi ile 3x3 matrislerde determinant hesabının pratik bir yolu olduğunu öğrendim.

* 1. Adım) matrisimizin ilk 2 satırını matrisin en altına yazarız.
* 2. Adım) soldan sağa aşağı yönde çapraz şeklinde matristeki sayılar çarpılır ve toplanır.
* 3. Adım) sağdan sola aşağı yönde çapraz şeklinde matristeki sayılar çarpılır ve toplanır.
* 4. Adım) 2. adımda bulduğumuz sonuçtan 3. adımda bulduğumuz sonucu çıkarırız ve elimizdeki değer 3x3 boyutundaki matrisimizin determinantı olur.
 
## Örnek 

      | 1 0 1 |
      | 2 1 4 |
      | 0 3 2 |
      | 1 0 1 |
      | 2 1 4 |

     (1*1*2)+(2*3*1)+(0*0*4)=8
     (1*1*0)+(4*3*1)+(2*0*2)=12
    -___________________________
                            (-4)
  Bu örnekte matrisimizin determinantı -4 çıktı. 

## Kaynak
[Wikipedia - Rule of Sarrus](https://en.wikipedia.org/wiki/Rule_of_Sarrus)
