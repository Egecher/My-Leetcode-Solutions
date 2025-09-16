# Approach
Diziye `last` isimli yeni bir metod ekledim. Bu metod, dizinin uzunluğunu (`this.length`) kontrol ediyor:
- Eğer dizi boş değilse → son elemanı `this[this.length - 1]` ile döndürüyor.
- Eğer dizi boşsa → `-1` döndürüyor.

Bu sayede herhangi bir diziden kolayca son elemanı alabiliyoruz.

# Complexity
- Time complexity:
  O(1), çünkü direkt son index’e erişiyoruz.
- Space complexity:
  O(1), ekstra bellek kullanılmıyor.

# Code
```javascript []
/**
 * @return {null|boolean|number|string|Array|Object}
 */
Array.prototype.last = function() {
    return this.length ? this[this.length - 1] : -1;
};


const arr = [1, 2, 3];
arr.last();
```