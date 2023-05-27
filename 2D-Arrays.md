# **Transpose of a matrix**

#include<stdio.h><br>
#include<stdlib.h><br>
#include<time.h><br>
#define R 10<br>
#define C 10<br>
<br>
void random(int l,int h,int r,int c);<br>
void display(int a[R][C],int r,int c);<br>
void read(int a[R][C],int t,int c);<br>
void tran(int a[R][C],int r,int c,int b[R][C]);<br>
void disp(int a[R][C],int r,int c);<br>
void io(int a[R][C],int b[R][C],int r,int c);<br>
<br>
int main()<br>
{<br>
    int l,h,r,c;<br>
<br>
    printf("Enter lower,upper limit:\n ");<br>
    scanf("%d%d",&l,&h);<br>
    printf("Enter row and column:\n");<br>
    scanf("%d%d",&r,&c);<br>
    random(l,h,r,c);<br>
<br>
    int a[R][C];<br>
    int b[R][C];<br>
    read(a,r,c);<br>
    display(a,r,c);<br>
    io(a,b,r,c);<br>
}<br>
void io(int a[R][C],int b[R][C],int r,int c)<br>
{<br>
    FILE* fp=fopen("out.txt","w");;<br>
    clock_t start,stop;<br>
    start=clock();<br>
    tran(a,r,c,b);<br>
    int i,j;<br>
    for(i=0;i<c;i++)<br>
    {<br>
        for(j=0;j<r;j++)<br>
        {<br>
          fprintf(fp,"%d  ",b[i][j]);<br>
        }<br>
        fprintf(fp,"\n");<br>
    }<br>
    fprintf(fp,"\n");<br>
    stop=clock();<br>
    display(b,c,r);<br>
    float time_r=(float)(stop-start) / CLOCKS_PER_SEC;<br>
    fprintf(fp,"For the %d rows and %d columns transpose taken the time as %f\n",r,c,time_r);<br>
<br>
}<br>
void tran(int a[R][C],int r,int c,int b[R][C])<br>
{<br>
    int i,j;<br>
<br>
    for(i=0;i<r;i++)<br>
    {<br>
        for(j=0;j<c;j++)<br>
        {<br>
            b[j][i]=a[i][j];<br>
<br>
        }<br>
<br>
    }<br>
}<br>
void display(int a[R][C],int r,int c)<br>
{<br>
    int i,j;<br>
    for(i=0;i<r;i++)<br>
    {<br>
        for(j=0;j<c;j++)<br>
        {<br>
            printf("%d  ",a[i][j]);<br>
        }<br>
        printf("\n");<br>
    }<br>
}<br>
void random(int l,int h,int r,int c)<br>
{<br>
    FILE* fp=fopen("give.txt","w");<br>
    int i,j,t;<br>
    for(i=0;i<r;i++)<br>
    {<br>
        for(j=0;j<c;j++)<br>
        {<br>
            t=rand()%(h-l)+l;<br>
            fprintf(fp,"%d ",t);<br>
        }<br>
        fprintf(fp,"\n");<br>
    }<br>
    fclose(fp);<br>
}<br>
void read(int a[R][C],int t,int c)<br>
{<br>
    int i,j,x;<br>
    FILE* fp;<br>
    fp = fopen("give.txt", "r");<br>
    for (i = 0; i < t; i++)<br>
    {<br>
         for(j=0;j<c;j++)<br>
            {<br>
              fscanf(fp, "%d", &x);<br>
              a[i][j] = x;<br>
    }<br>
    }<br>
    fclose(fp);<br>
}<br>
---------------------------------------------------------------------------------------------------------------------------------------------------<br>

# **Multiplication of a matrix**

#include<stdio.h><br>
#include<stdlib.h><br>
#include<time.h><br>
#define R 10<br>
#define C 10<br>
<br>
void random(int l,int h,int r,int c);<br>
void display(int a[R][C],int r,int c);<br>
void read(int a[R][C],int t,int c);<br>
void mult(int a[R][C],int r1,int c1,int b[R][C],int r2,int c2,int res[R][C]);<br>
void multi(int a[R][C],int r1,int c1,int b[R][C],int r2,int c2,int res[R][C]);<br>
void disp(int a[R][C],int r,int c);<br>
<br>
<br>
int main()<br>
{<br>
    int l1,h1,l2,h2,r1,c1,r2,c2;<br>
    int a[R][C];<br>
    int b[R][C];<br>
    int res[R][C]={0};<br>
<br>
    printf("Enter lower,upper limit for 1st matrix:\n ");<br>
    scanf("%d%d",&l1,&h1);<br>
    printf("Enter row and column of 1st matrix:\n");<br>
    scanf("%d%d",&r1,&c1);<br>
    random(l1,h1,r1,c1);<br>
    read(a,r1,c1);<br>
    printf("      The 1st matrix is    \n");<br>
<br>
    display(a,r1,c1);<br>
    printf("Enter lower,upper limit for 2nd matrix:\n ");<br>
    scanf("%d%d",&l2,&h2);<br>
    printf("Enter row and column of 2nd matrix:\n");<br>
    scanf("%d%d",&r2,&c2);<br>
    if(c1!=r2)<br>
    {<br>
        printf("it can't be done\n");<br>
        exit(0);<br>
    }<br>
<br>
    random(l2,h2,r2,c2);<br>
    read(b,r2,c2);<br>
<br>
     printf("      The 2nd matrix is    \n");<br>
    display(b,r2,c2);<br>
    multi(a,r1,c1,b,r2,c2,res);<br>
<br>
}<br>
void multi(int a[R][C],int r1,int c1,int b[R][C],int r2,int c2,int res[R][C])<br>
{<br>
    FILE* fp=fopen("out.txt","w");<br>
    clock_t start,stop;<br>
    start=clock();<br>
    mult(a,r1,c1,b,r2,c2,res);<br>
<br>
    int i,j;<br>
    for(i=0;i<r1;i++)<br>
    {<br>
        for(j=0;j<c2;j++)<br>
        {<br>
        fprintf(fp,"%d  ",res[i][j]);<br>
        }<br>
        fprintf(fp,"\n");<br>
    }<br>
    fprintf(fp,"\n");<br>
    stop=clock();<br>
    printf("\n The resul matric is :\n");<br>
   display(res,r1,c2);<br>
    float time_r=(float)(stop-start) / CLOCKS_PER_SEC;<br>
    fprintf(fp,"For the %d rows and %d columns transpose taken the time as %f\n",r1,c2,time_r);<br>
}<br>
void mult(int a[R][C],int r1,int c1,int b[R][C],int r2,int c2,int res[R][C])<br>
{<br>
    int i,j,k;<br>
    for(i=0;i<r1;i++)<br>
    {<br>
        for(j=0;j<c2;j++)<br>
        {<br>
            for(k=0;k<c1;k++)<br>
            {<br>
                res[i][j]=res[i][j]+a[i][k]*b[k][j];<br>
            }<br>
        }<br>
    }<br>
}<br>
void display(int a[R][C],int r,int c)<br>
{<br>
    int i,j;<br>
    for(i=0;i<r;i++)<br>
    {<br>
        for(j=0;j<c;j++)<br>
        {<br>
            printf("%d  ",a[i][j]);<br>
        }<br>
        printf("\n");<br>
    }<br>
}<br>
void random(int l,int h,int r,int c)<br>
{<br>
    FILE* fp=fopen("give.txt","w");<br>
    int i,j,t;<br>
    for(i=0;i<r;i++)<br>
    {<br>
        for(j=0;j<c;j++)<br>
        {<br>
            t=rand()%(h-l)+l;<br>
            fprintf(fp,"%d ",t);<br>
        }<br>
        fprintf(fp,"\n");<br>
    }<br>
    fclose(fp);<br>
}<br>
void read(int a[R][C],int t,int c)<br>
{<br>
    int i,j,x;<br>
    FILE* fp;<br>
    fp = fopen("give.txt", "r");<br>
    for (i = 0; i < t; i++)<br>
    {<br>
         for(j=0;j<c;j++)<br>
            {<br>
              fscanf(fp, "%d", &x);<br>
              a[i][j] = x;<br>
    }<br>
    }<br>
    fclose(fp);<br>
}<br>

----------------------------------------------------------------------------------------------------------------------------------------------------<br>

# **Inverse of a matrix**

#include<stdio.h><br>
#include<stdlib.h><br>
#include<math.h><br>
#include<time.h><br>
#define R 10<br>
#define C 10<br>
<br>
/*/function prototype that are being created<br>*
void cofactor(float [R][C], float);<br>
float determinant(float [R][C], float);<br>
void transpose(float [R][C], float [R][C], float);<br>
void de(float a[R][C],int n);<br>
void read(float a[R][C],int n);<br>
void display(float a[R][C],int n);<br>
void random(int l,int h,int n);<br>
<br>
int main()<br>
{<br>
  float a[R][C];<br>
  int n, d;<br>
  int i, j,l,h;<br>
  printf("Enter lower and higher limit:\n");<br>
  scanf("%d%d",&l,&h);<br>
  printf("Enter the order of the Matrix: ");<br>
  scanf("%d", &n);<br>
  random(l,h,n);<br>
  read(a,n);<br>
  printf("The matrix is :\n");<br>
  display(a,n);<br>
  de(a,n);<br>
}<br>
void de(float a[R][C],int n)<br>
{<br>
    FILE* fp=fopen("out.txt","w");<br>
    int i,j;<br>
    float time_r;<br>
    clock_t start,stop;<br>
    start=clock();<br>
    int  d = determinant(a, n);<br>
    if (d == 0)<br>
    printf("Since the determinant is zerp (0), therefor inverse is not possible.");<br>
    else<br>
    cofactor(a, n);<br>
    stop=clock();<br>
   time_r=(float)(stop-start)/CLOCKS_PER_SEC;<br>
  fprintf(fp,"For the %d rows and %d columns transpose taken the time as %f\n",n,n,time_r);<br>
<br>
}<br>
void read(float a[R][C],int n)<br>
{<br>
    int i,j;<br>
    float x;<br>
    FILE *fp;<br>
    fp = fopen("give.txt", "r");<br>
    for (i = 0; i < n; i++)<br>
    {<br>
          for(j=0;j<n;j++)<br>
            {<br>
              fscanf(fp, "%f", &x);<br>
              a[i][j] = x;<br>
            }<br>
    }<br>
     fclose(fp);<br>
}<br>
<br>
void display(float a[R][C],int n)<br>
{<br>
    int i,j;<br>
    for(i=0;i<n;i++)<br>
    {
        for(j=0;j<n;j++)<br>
        {<br>
            printf("%f  ",a[i][j]);<br>
        }<br>
        printf("\n");<br>
    }<br>
}<br>
void random(int l,int h,int n)<br>
{<br>
    FILE* fp=fopen("give.txt","w");<br>
    int i,j,t;<br>
    for(i=0;i<n;i++)<br>
    {<br>
        for(j=0;j<n;j++)<br>
        {<br>
            t=rand()%(h-l)+l;<br>
            fprintf(fp,"%d ",t);<br>
        }<br>
        fprintf(fp,"\n");<br>
    }<br>
    fclose(fp);<br>
}<br>
<br>
<br>
// function for the calculation of determinant<br>
float determinant(float a[R][C], float k)<br>
{
  float s = 1, det = 0, b[R][C];<br>
  int i, j, m, n, c;<br>
  if (k == 1)<br>
    {<br>
     return (a[0][0]);<br>
    }<br>
    else<br>
    {<br>
     det = 0;<br>
     for (c = 0; c < k; c++)<br>
       {<br>
        m = 0;<br>
        n = 0;<br>
        for (i = 0;i < k; i++)<br>
          {<br>
            for (j = 0 ;j < k; j++)<br>
              {<br>
                b[i][j] = 0;<br>
                if (i != 0 && j != c)<br>
                 {<br>
                   b[m][n] = a[i][j];<br>
                   if (n < (k - 2))<br>
                    n++;<br>
                   else<br>
                    {<br>
                     n = 0;<br>
                     m++;<br>
                     }<br>
                   }<br>
               }<br>
             }<br>
          det = det + s * (a[0][c] * determinant(b, k - 1));<br>
          s = -1 * s;<br>
          }<br>
    }<br>
<br>
    return (det);<br>
}<br>
<br>
<br>
// function for cofactor calculation<br>
void cofactor(float num[R][C], float f)<br>
{<br>
 float b[R][C], fac[R][C];<br>
 int p, q, m, n, i, j;<br>
 for (q = 0;q < f; q++)<br>
 {<br>
   for (p = 0;p < f; p++)<br>
    {<br>
     m = 0;<br>
     n = 0;<br>
     for (i = 0;i < f; i++)<br>
     {<br>
       for (j = 0;j < f; j++)<br>
        {<br>
          if (i != q && j != p)<br>
          {<br>
            b[m][n] = num[i][j];<br>
            if (n < (f - 2))<br>
                n++;<br>
            else<br>
             {<br>
               n = 0;<br>
               m++;<br>
               }<br>
            }<br>
        }<br>
      }<br>
      fac[q][p] = pow(-1, q + p) * determinant(b, f - 1);<br>
    }<br>
  }<br>
  transpose(num, fac, f);<br>
    }<br>
<br>
<br>
///function to find the transpose of a matrix<br>
void transpose(float num[R][C], float fac[R][C], float r)<br>
{<br>
   FILE * fp=fopen("out.txt","w");<br>
  int i, j;<br>
  float b[R][C], inverse[R][C], d;<br>
<br>
  for (i = 0;i < r; i++)<br>
    {<br>
     for (j = 0;j < r; j++)<br>
       {<br>
         b[i][j] = fac[j][i];<br>
        }<br>
        }<br>

  d = determinant(num, r);<br>
  for (i = 0;i < r; i++)<br>
    {<br>
     for (j = 0;j < r; j++)<br>
       {<br>
        inverse[i][j] = b[i][j] / d;<br>
        }<br>
    }<br>
<br>
   printf("\nThe inverse of matrix: \n");<br>
   for (i = 0;i < r; i++)<br>
    {<br>
     for (j = 0;j < r; j++)<br>
       {<br>
         printf("\t%f", inverse[i][j]);<br>
        }<br>
    printf("\n");<br>
     }<br>
     for (i = 0;i < r; i++)<br>
    {<br>
     for (j = 0;j < r; j++)<br>
       {<br>
         fprintf(fp,"\t%f", inverse[i][j]);<br>
        }<br>
    fprintf(fp,"\n");<br>
     }<br>
}<br>



