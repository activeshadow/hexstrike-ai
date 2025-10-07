FROM kalilinux/kali-rolling

ENV TZ=Etc/UTC
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

RUN apt update && apt install -y kali-linux-headless

# TODO: install additional security tools needed but not included by default in Kali

ADD https://raw.githubusercontent.com/git/git/master/contrib/completion/git-prompt.sh /root/.bash/git-prompt.sh
RUN chmod +x /root/.bash/git-prompt.sh \
  && echo "\nsource ~/.bash/git-prompt.sh" >> /root/.bashrc \
  && echo "export GIT_PS1_SHOWCOLORHINTS=true" >> /root/.bashrc \
  && echo "export PROMPT_COMMAND='__git_ps1 \"\W\" \" » \"'" >> /root/.bashrc
