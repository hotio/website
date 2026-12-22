---
hide:
  - toc
title: hotio/qbitmanage
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/StuffAnThings/qbit_manage){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag23667" onclick="CopyToClipboard('tag23667');return false;" class="tag-decoration">nightly</div><div id="tag24028" onclick="CopyToClipboard('tag24028');return false;" class="tag-decoration">nightly-baec549</div><div id="tag3098" onclick="CopyToClipboard('tag3098');return false;" class="tag-decoration">nightly-74d42414afc09e4216dbfa046f6322df11cb5120</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/baec5492bf57fe206bfa84963c5c0d4ed8e8c536" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/50596669543" target="_blank">2026-12-20 07:29:56</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag16103" onclick="CopyToClipboard('tag16103');return false;" class="tag-decoration">release</div><div id="tag30942" onclick="CopyToClipboard('tag30942');return false;" class="tag-decoration">release-faacf18</div><div id="tag3009" onclick="CopyToClipboard('tag3009');return false;" class="tag-decoration">release-5.0.0</div><div id="tag19762" onclick="CopyToClipboard('tag19762');return false;" class="tag-decoration">release-v5</div><div id="tag3777" onclick="CopyToClipboard('tag3777');return false;" class="tag-decoration">release-v5.0</div><div id="tag19556" onclick="CopyToClipboard('tag19556');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/faacf18f30e71f7c04db6d7e6a16e86c793ed985" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/50941970549" target="_blank">2026-12-22 01:09:49</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="qbitmanage" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/qbitmanage
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      qbitmanage:
        container_name: qbitmanage
        image: ghcr.io/hotio/qbitmanage
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
