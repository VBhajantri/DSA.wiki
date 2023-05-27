# **Bubble sort**

#include<stdio.h><br>
#include<stdlib.h><br>

struct node<br>
{<br>
    int data;<br>
    struct node*next;<br>

};<br>
void random(int l, int h, int n);<br>
void add(struct node** head,int n);<br>
void delet(struct node** head);<br>
void display(struct node* head);<br>
void sort(struct node* head);<br>

int main()<br>
{<br>
     int l, h, n;<br>
    printf("enter range L-H and size\n");<br>
    scanf("%d%d%d", &l, &h, &n);<br>
    random(l, h, n);<br>
    char str[10];<br>
    int t;<br>
    FILE * fp=fopen("input.txt","r");<br>
    FILE * p=fopen("output.txt","w");<br>
    struct node * chead=NULL;<br>
    while(!feof(fp))<br>
    {<br>
        fscanf(fp,"%s",str);<br>
        t=atoi(str);<br>
        add(&head,t);<br>
    }<br>
    fclose(fp);<br>
    display(head);<br>
    printf("\n The random numbers of the file \n");<br>
    delet(&head);<br>
    display(head);<br>
    sort(head);<br>
    printf("\n\n Sorted list:\n");<br>
    display(head);<br>
    struct node*cur=head;<br>
    <br>
    while(cur)<br>
    {<br>
        fprintf(p,"%d ",cur->data);<br>
        cur=cur->next;<br>
    }<br>

<br>

}<br>
void sort(struct node* head)<br>
{
    struct node *i,*min;<br>
    struct node *j=NULL;<br>
    int si,temp;<br>
    do<br>
    {
        si=0;<br>
        i=head;<br>
        while(i->next!=j)<br>
        {<br>
            if(i->data>i->next->data)<br>
            {<br>
                temp=i->data;<br>
                i->data=i->next->data;<br>
                i->next->data=temp;<br>
                si=1;<br>
            }<br>
            i=i->next;<br>
        }<br>
        j=i;<br>
    }while(si);<br>
}<br>
void delet(struct node** head)<br>
{<br>
    struct node *cur=*head;<br>
    *head=(*cur).next;<br>
    free(cur);<br>
}<br>
void display(struct node* head)<br>
{<br>
    struct node* cur=head;<br>
    while(cur)<br>
    {<br>
        printf("%d ",cur->data);<br>
        cur=cur->next;<br>
    }<br>
}<br>
void random(int l, int h, int n)<br>
{<br>
    int i, r;<br>
    FILE *fp;<br>
    fp = fopen("input.txt", "w");<br>
    for (i = 0; i < n; i++)<br>
    {<br>
        r = rand() % (h - l) + l;<br>
        fprintf(fp, "%d\t", r);<br>
    }<br>
    fclose(fp);<br>
}<br>

void add(struct node**head,int t)<br>
{<br>
    struct node*p;<br>
    p=(struct node*)malloc(sizeof(struct node));<br>
    if(p==NULL)<br>
    {
        perror("space not available\n");<br>
        return;<br>
    }<br>
    p->data=t;<br>
    p->next=*head;<br>
<br>
    *head=p;<br>
}<br>

----------------------------------------------------------------------------------------------------------------------------------------------------<br>
# **Merge sort**<br>

#include<stdio.h><br>
#include<stdlib.h><br>
#include<time.h><br>
<br>
struct node<br>
{<br>
  int data;<br>
  struct node * next;<br>
};<br>
<br>
void add(struct node ** head,int n);<br>
void sort(struct node* head,int n);<br>
void display(struct node* head);<br>
struct node* SortedMerge(struct node* a, struct node* b);<br>
void random(int l,int h,int n);<br>
void delet(struct node**head);<br>
void FrontBackSplit(struct node * source,struct node ** frontRef, struct node ** backRef);<br>
void mergesort(struct node ** head);<br>
int main()<br>
{<br>
    int l, h, n;<br>
    printf("enter range L-H and size\n");<br>
    scanf("%d%d%d", &l, &h, &n);<br>
    random(l, h, n);<br>
    char str[10];<br>
    int t;<br>
    FILE * fp=fopen("input.txt","r");<br>
    FILE *p =fopen("output.txt","w");<br>
    struct node * head=NULL;<br>
   while(!feof(fp))<br>
    {<br>
        fscanf(fp,"%s",str);<br>
        t=atoi(str);<br>
        add(&head,t);<br>
    }<br>
    fclose(fp);<br>
    display(head);<br>
    printf("\n The random numbers of the file \n");<br>
    delet(&head);<br>
    display(head);<br>
<br>
<br>
    sort(head,n);<br>
}<br>
void sort(struct node*head,int n)<br>
{<br>
    clock_t start,stop;<br>
    start=clock();<br>
    mergesort(&head);<br>
    printf("\n\n Sorted list:\n");<br>
    display(head);<br>
    stop = clock();<br>
    struct node*cur=head;<br>
    FILE*fp=fopen("output.txt","w");<br>
    while(cur)<br>
    {<br>
        fprintf(fp,"%d ",cur->data);<br>
        cur=cur->next;<br>
    }<br>
    fprintf(fp,"\n");<br>
        float time_r = (float)(stop - start) / CLOCKS_PER_SEC;<br>
        fprintf(fp, "merge  %d   %f sec\n", n, time_r);<br>
<br>
}<br>
void display(struct node * head)<br>
{<br>
    struct node * cur=head;<br>
    while(cur)<br>
    {<br>
        printf("%d\t",cur->data);<br>
        cur=cur->next;<br>
    }<br>
}<br>
void delet(struct node**head)<br>
{<br>
    struct node * cur= * head;<br>
    * head=cur->next;<br>
    free(cur);<br>
}<br>
void add(struct node ** head,int n)<br>
{<br>
    struct node * p;<br>
    p=(struct node * )malloc(sizeof(struct node));<br>
    if(p==NULL)<br>
    {<br>
        printf("insuff\n");<br>
        exit(0);<br>
    }<br>
    p->data=n;<br>
    p->next= * head;<br>
<br>
    * head=p;<br>
}<br>
void mergesort(struct node ** head)<br>
{<br>
    struct node * cur = * head;<br>
    struct node * a;<br>
    struct node * b;<br>
<br>
<br>
    if ((cur == NULL) || (cur->next == NULL)) {<br>
        return;<br>
    }<br>
<br>
<br>
    FrontBackSplit(cur, &a, &b);<br>
<br>
<br>
    mergesort(&a);<br>
    mergesort(&b);<br>
<br>
<br>
    * head = SortedMerge(a, b);<br>
<br>
}<br>
struct node * SortedMerge(struct node * a, struct node * b)<br>
{<br>
    struct node * result = NULL;<br>
<br>
<br>
    if (a == NULL)<br>
        return (b);<br>
    else if (b == NULL)<br>
        return (a);<br>
<br>
<br>
    if (a->data <= b->data) {<br>
        result = a;<br>
        result->next = SortedMerge(a->next, b);<br>
    }<br>
    else {<br>
        result = b;<br>
        result->next = SortedMerge(a, b->next);<br>
    }<br>
    return (result);<br>
}<br>
void FrontBackSplit(struct node * source,struct node ** frontRef, struct node ** backRef)<br>
{<br>
    struct node * fast;<br>
    struct node * slow;<br>
    slow = source;<br>
    fast = source->next;<br>
<br>
<br>
    while (fast != NULL) {<br>
        fast = fast->next;<br>
        if (fast != NULL) {<br>
            slow = slow->next;<br>
            fast = fast->next;<br>
        }<br>
    }<br>
<br>
<br>
    *frontRef = source;<br>
    *backRef = slow->next;<br>
    slow->next = NULL;<br>
}<br>
void random(int l,int h,int n)<br>
{<br>
    int i,r;<br>
    FILE*fp=fopen("input.txt","w");<br>
    for(i=0;i<n;i++)<br>
    {<br>
        r=rand()%(h-l)+l;<br>
        fprintf(fp,"%d  ",r);<br>
    }<br>
    fclose(fp);<br>
}<br>

--------------------------------------------------------------------------------------------------------------------------------------------------<br>
# **Selection sort**

#include<stdio.h><br>
#include<stdlib.h><br>
#include<time.h><br>
<br>
struct node<br>
{
    int data;<br>
    struct node*next;<br>
<br>
};<br>
void random(int l, int h, int n);<br>
void add(struct node** head,int n);<br>
void read(struct node* head);<br>
void display(struct node* head);<br>
void sort(struct node* head,int n);<br>
void ssort(struct node* head);<br>
void delet(struct node** head);<br>
<br>
int main()<br>
{<br>
     int l, h, n;<br>
     <br>
    printf("enter range L-H and size\n");<br>
    scanf("%d%d%d", &l, &h, &n);<br>
    random(l, h, n);<br>
    char str[10];<br>
    int t;<br>
    FILE * fp=fopen("input.txt","r");<br>
    FILE* p=fopen("output.txt","w");<br>
    struct node* head=NULL;<br>
   while(!feof(fp))<br>
    {<br>
        fscanf(fp,"%s",str);<br>
        t=atoi(str);<br>
        add(&head,t);<br>
    }<br>
    fclose(fp);<br>
    display(head);<br>
    printf("\n The random numbers of the file \n");<br>
    delet(&head);<br>
    display(head);<br>
    sort(head,n);<br>
}<br>
void sort(struct node* head,int n)<br>
{<br>
    clock_t start,stop;<br>
    start=clock();<br>
    ssort(head);<br>
    printf("\n\n Sorted list:\n");<br>
    display(head);<br>
    stop = clock();<br>
    struct node* cur=head;<br>
    FILE* fp=fopen("output.txt","w");<br>
    while(cur)<br>
    {
        fprintf(fp,"%d ",cur->data);<br>
        cur=cur->next;<br>
    }<br>
    fprintf(fp,"\n");<br>
        float time_r = (float)(stop - start) / CLOCKS_PER_SEC;<br>
        fprintf(fp, "selection  %d   %f sec\n", n, time_r);<br>
}<br>
void ssort(struct node* head)<br>
{<br>
    struct node* i,* j,* min;<br>
    int temp;<br>
    for(i=head;i!=NULL;i=i->next)<br>
    {<br>
        min=i;<br>
        for(j=i->next;j!=NULL;j=j->next)<br>
        {<br>
            if(min->data>j->data)<br>
            {<br>
                min=j;<br>
            }<br>
        }<br>
        temp=i->data;<br>
        i->data=min->data;<br>
        min->data=temp;<br>
    }<br>
}<br>
void delet(struct node** head)<br>
{<br>
    struct node * cur=*head;<br>
    * head=( * cur)->next;<br>
    free(cur);<br>
}<br>
void display(struct node* head)<br>
{<br>
    struct node* cur=head;<br>
    while(cur)<br>
    {<br>
        printf("%d ",cur->data);<br>
        cur=cur->next;<br>
    }<br>
}<br>
void random(int l, int h, int n)<br>
{<br>
    int i, r;<br>
    FILE *fp;
    fp = fopen("input.txt", "w");<br>
    for (i = 0; i < n; i++)<br>
    {<br>
        r = rand() % (h - l) + l;<br>
        fprintf(fp, "%d\t", r);<br>
    }<br>
    fclose(fp);<br>
}<br>
<br>
void add(struct node** head,int t)<br>
{<br>
    struct node* p;<br>
    p=(struct node*)malloc(sizeof(struct node));<br>
    if(p==NULL)<br>
    {<br>
        perror("space not available\n");<br>
        return;<br>
    }<br>
    p->data=t;<br>
    p->next= *head;<br>
    *head=p;<br>
}<br>


