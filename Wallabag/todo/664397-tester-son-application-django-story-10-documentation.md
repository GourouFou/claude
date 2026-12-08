---
title: "Tester son application — Django Story 1.0 documentation"
url: "http://django-story.readthedocs.org/en/latest/src/008.tp.todo.tests.html"
domain: "django-story.readthedocs.org"
created_at: "2017-05-23T02:17:52+0200"
updated_at: "2017-05-23T02:17:52+0200"
language: ""
reading_time: 1
wallabag_id: 664397
status: unread
tags: []
---

# Tester son application — Django Story 1.0 documentation

Source : [django-story.readthedocs.org](http://django-story.readthedocs.org/en/latest/src/008.tp.todo.tests.html)

## Récapitulatif

Nous avons maintenant une application qui fonctionne.

Cependant nous allons sûrement la faire vivre et en modifiant quelque chose, on risque de créer des bugs.

Pour éviter cela, nous allons tester toutes nos views afin d’être sur qu’elle se comporte correctement.

## Notre fichier de test

**tests.py**

Un squelette est créé automatiquement lors de la création de notre app.

    """
    This file demonstrates writing tests using the unittest module. These will pass
    when you run "manage.py test".

    Replace this with more appropriate tests for your application.
    """

    from django.test import TestCase


    class SimpleTest(TestCase):
        def test_basic_addition(self):
            """
            Tests that 1 + 1 always equals 2.
            """
            self.assertEqual(1 + 1, 2)

## Tester l’affichage de la liste

Pour commencer, nous allons créer une liste de tâche reprenant tous les cas de figures dans la méthode setUp

    # -*- coding: utf-8 -*-
    """
    Todo : Tests
    """
    from django.test import TestCase
    from django.core.urlresolvers import reverse

    from todo.models import Task


    class TodoTest(TestCase):

        def setUp(self):
            self.task1 = Task.objects.create(content=u'Ma première tâche', is_resolved=True)
            task2 = Task.objects.create(content=u'Ma seconde tâche', is_resolved=False)
            task3 = Task.objects.create(content=u'Ma troisième tâche', is_resolved=True)
            task4 = Task.objects.create(content=u'Ma quatrième tâche', is_resolved=False)

Ensuite nous allons ajouter nos méthodes, une méthode par test

    def test_task_list(self):
        url = reverse('tasks-list')

        response = self.client.get(url)
        self.assertEqual(response.status_code, 200)
        self.assertEqual(len(response.context['object_list']), Task.objects.count())

## Conclusion

Rien de bien compliqué, pour lancer nos tests

    $ python manage.py test todo
    Creating test database for alias 'default'...
    ......
    ----------------------------------------------------------------------
    Ran 6 tests in 0.206s

    OK
    Destroying test database for alias 'default'...

Il faudra, au préalable, créer la base test_tuto_django_bdd et donner les droits à l’utilisateur tuto_django_user.
