#include <stdio.h>
#include <math.h>
void sandclock(int N,char ch) {
	//首先判断行数k
	int k;
	for (k = 1; k < sqrt(N); k++) {
		if ((k + 1) * (k + 1) * 2 - 1 > N && N >= k * k * 2 - 1) { break; }
	}
	//然后先打印沙漏的上半部分
	for (int i = 0; i < k; i++) {
		for (int j = 0; j < i; j++) {
			printf(" ");
		}
		for (int j = 0; j < 2 * k - 1 - 2 * i; j++) {
			printf("%c", ch);
		}
		printf("\n");
	}
	//再打印沙漏的下半部分
	for (int i = 1; i <= k - 1; i++) {
		for (int j = 0; j < k - 1 - i; j++) {
			printf(" ");
		}
		for (int j = 0; j < 2 * i + 1; j++) {
			printf("%c", ch);
		}
		printf("\n");
	}
	int remain = N - 2 * k * k + 1;
	printf("%d", remain);
}
