
/*
	#1 ±£Áô×Ö 
	#2	±êÊ¶·û 
	#3	Êý×Ö 
	#4	ÔËËã·û 
	#5	½çÏÞ·û
	#6 	ÅÐ¶Ï·û 
*/

#include <iostream>
#include <string.h>
#include <stdio.h>
#include <algorithm>
#include <fstream>
#include <set>
#include <vector>
using namespace std;
set<string>keywords;
set<string>operators;
set<string>judgers;
set<string>Delimiter;
vector<string>output;


int main(int argc, char** argv) {
	string inputstr,tempstr;
	int lineindex=0,firstchar=0;
	ifstream fin("soursetext.txt");
	ofstream ofin("lex_i_cal_text.txt");
	ofin<<"#1±£Áô×Ö #2±êÊ¶·û #3Êý×Ö #4ÔËËã·û #5½çÏÞ·û #6ÅÐ¶Ï·û"<<"\n";
	
	string keyword[17]={"array","break","do","end","else",
					"for","function","in","if","let","nill",
					"of","to","type","then","var","while"};								
	string operate[7]={"+","-","*","\\","%","&","="};
	string judger[6]={"<",">","==","<=",">=","<>"};
	string limite[8]={"{","}","[","]","(",")",";",","};
	
	for(int i=0;i<17;i++)
		keywords.insert(keyword[i]);
	for(int i=0;i<7;i++)
		operators.insert(operate[i]);
	for(int i=0;i<6;i++)
		judgers.insert(judger[i]);
	for(int i=0;i<8;i++)
		Delimiter.insert(limite[i]); 
	
	getline(fin,inputstr);
	if(inputstr=="Let"){
		while(fin.peek()!=EOF){
			lineindex++;
			tempstr.clear();
			getline(fin,inputstr);
			if(inputstr=="End")
				break;
			else
				inputstr+=' ';
			bool digit=false,alphabet=false,underline=false,other=false;
			int floatpoint=0;
			for(int i=0;i<inputstr.size();i++){
				if(inputstr[i]!=32&&inputstr[i]!=9){
					if(isalpha(inputstr[i]))alphabet=true;
					else if(isdigit(inputstr[i]))digit=true;
					else if(inputstr[i]=='_')underline=true;
					else {
						if(inputstr[i]=='.'){
							if(floatpoint==0)floatpoint=1;
							else floatpoint=-1;
						}
						else other=true;
					}
						tempstr+=inputstr[i];
						firstchar++;
				}
				else{
					if(!tempstr.empty()&&firstchar<=20){
						if(!other){
							if(!underline){
								if(digit&&!alphabet){
									if(floatpoint==0||floatpoint==1)
										ofin<<lineindex<<" "<<"#3"<<" "<<tempstr<<"\n";
									else
										printf("Line %d : ERROR:illgal identifier\n",lineindex);
									}
								else if(!digit&&alphabet){
									if(keywords.find(tempstr)!=keywords.end())
										ofin<<lineindex<<"  "<<"#1"<<"  "<<tempstr<<"\n";
									else
										ofin<<lineindex<<"  "<<"#2"<<"  "<<tempstr<<"\n";
								}
								else if(!isdigit(tempstr[0]))
									ofin<<lineindex<<"  "<<"#2"<<"  "<<tempstr<<"\n";
								else
									printf("Line %d : ERROR:illgal identifier\n",lineindex);	
							}
							else if(!isdigit(tempstr[0]))
								ofin<<lineindex<<"  "<<"#2"<<"  "<<tempstr<<"\n";
							else
								printf("Line %d : ERROR:illgal identifier\n",lineindex);	
						}
						else{
							if(operators.find(tempstr)!=operators.end())
								ofin<<lineindex<<"  "<<"#4"<<"  "<<tempstr<<"\n";
							else if(judgers.find(tempstr)!=judgers.end())
								ofin<<lineindex<<"  "<<"#6"<<" "<<tempstr<<"\n";
							else if(Delimiter.find(tempstr)!=Delimiter.end())
								ofin<<lineindex<<"  "<<"#5"<<"  "<<tempstr<<"\n";
							else
								printf("Line %d : ERROR:illgal identifier\n",lineindex);		
						}
					}
					else{
						if(firstchar>20)
							printf("Line %d : ERROR:identifier is too long\n",lineindex);
					}
					tempstr.clear();
					firstchar=0;
					digit=false;
					alphabet=false;
					underline=false;
					other=false;
					floatpoint=0;
				}
			}
		}
		if(inputstr!="End")
			printf("Line %d : ERROR:cannot find exit\n",lineindex);
	}
	else
		printf("Line %d : ERROR:cannot find entrance\n",lineindex);
	fin.close();
	ofin.close();
	return 0;
}