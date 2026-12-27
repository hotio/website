---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag7180" onclick="CopyToClipboard('tag7180');return false;" class="tag-decoration">nightly</div><div id="tag5904" onclick="CopyToClipboard('tag5904');return false;" class="tag-decoration">nightly-8df1335</div><div id="tag9279" onclick="CopyToClipboard('tag9279');return false;" class="tag-decoration">nightly-bf2a38951148f976af9f6cb12ab2d20aaa4e9b4d</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/8df1335a779ae5ef3e0a4feb983260cfcbd78b93" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52166202620" target="_blank">2026-12-27 20:21:56</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18276" onclick="CopyToClipboard('tag18276');return false;" class="tag-decoration">release</div><div id="tag13034" onclick="CopyToClipboard('tag13034');return false;" class="tag-decoration">release-5b75618</div><div id="tag3736" onclick="CopyToClipboard('tag3736');return false;" class="tag-decoration">release-5.2.0</div><div id="tag26297" onclick="CopyToClipboard('tag26297');return false;" class="tag-decoration">release-v5</div><div id="tag11038" onclick="CopyToClipboard('tag11038');return false;" class="tag-decoration">release-v5.2</div><div id="tag8754" onclick="CopyToClipboard('tag8754');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/5b756184bdd42870abfe350954b311977d52e027" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51898027381" target="_blank">2026-12-26 04:40:19</a></td></tr>
<tr><td><div id="tag30861" onclick="CopyToClipboard('tag30861');return false;" class="tag-decoration">testing</div><div id="tag28842" onclick="CopyToClipboard('tag28842');return false;" class="tag-decoration">testing-342fa0b</div><div id="tag5482" onclick="CopyToClipboard('tag5482');return false;" class="tag-decoration">testing-5.2.1RC2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/342fa0b3605db8db31e3951844d88d1b07c68de2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52036240314" target="_blank">2026-12-27 01:10:57</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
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
