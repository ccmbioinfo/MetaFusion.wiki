RUN conda install -y R=3.5.1 && \
    conda install -c bioconda -y bedtools==2.27
RUN \
  R -e 'chooseCRANmirror(ind=52); install.packages("BiocManager", repos = "http://cran.us.r-project.org"); BiocManager::install("RBGL")'
RUN pip install pybedtools==0.8.1
RUN pip install pandas==0.24.2
#PERL STUFF
RUN curl -L http://cpanmin.us | perl - App::cpanminus
RUN cpanm Set::IntervalTree JSON::XS