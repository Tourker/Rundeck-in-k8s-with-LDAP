FROM rundeck/rundeck:5.18.0

# ОПЦИОНАЛЬНО! Скачиваем rundeck-cli - это утилита дает доступ к консольным командам rundeck.

RUN wget https://github.com/rundeck/rundeck-cli/releases/download/v2.0.9/rundeck-cli_2.0.9-1_all.deb -O /tmp/rundeck-cli.deb \


    && sudo dpkg -i /tmp/rundeck-cli.deb \
    && sudo rm -f /tmp/rundeck-cli.deb

# Рабочая директория

WORKDIR /home/rundeck

# Копируем шаблоны Remco внутрь образа, меняем владельца на rundeck

COPY --chown=rundeck:rundeck ./remco/templates/rundeck-config.properties /etc/remco/templates/rundeck-config.properties
COPY --chown=rundeck:rundeck ./remco/templates/jaas-ldap.conf /home/rundeck/etc/jaas-ldap.conf

# Копируем ACL политики
COPY --chown=rundeck:rundeck ./acl_rundeck/ /home/rundeck/etc/
